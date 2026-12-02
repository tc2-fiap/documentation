# Relatório de incidente — o `kind` não subia na máquina do desenvolvedor

**Status: aberto, intermitente, causa desconhecida.** O `kind` falhou repetidamente numa máquina durante a Fase 3, funcionou por uma janela em 30/11/2026 sem mudança identificável e voltou a falhar, sob demanda, em 01/12/2026 (§7). No caminho apareceu também um problema separado de AppArmor, que afeta o k3s e não o `kind` (§6). O relatório registra o que aconteceu, o que foi descartado, o que foi concluído errado na época e o que capturar se o problema voltar.

**Em uso hoje:** o sistema roda em k3s, com 14 pods, `scripts/smoke.sh` 50/50 (52/52 com as notificações pela Lambda local) e `security-test.sh` sem achados. A investigação do `kind` não foi refeita desde 01/12/2026.

## 1. Resumo

- **O que falhou:** `kind create cluster --config repos/orchestration/kind/cluster-config.yaml` ou nunca iniciava o nó, ou iniciava e em seguida o `kubelet` do nó era morto em loop. O mesmo `kind` funcionava na outra máquina do desenvolvedor (hoje inacessível, então não houve comparação).
- **O que sabemos:** o sintoma é um `SIGKILL` (saída 137) vindo de fora do contêiner; não é memória, nem a versão da imagem do nó, nem uma rede Docker antiga, nem o daemon do Docker, nem o nome do cluster, nem a carga do host. O log do kernel, o Docker e o containerd **não registram quem enviou** (§7).
- **O que não sabemos:** *por que* acontece e *por que funcionou por um tempo*. As duas perguntas estão abertas.
- **Estado atual:** o `kind` **não é confiável nesta máquina**. Funcionou em 30/11/2026 (13 pods saudáveis, `scripts/smoke.sh` 21/21) e falha toda vez em 01/12/2026 com a mesma configuração. O k3s funciona o tempo todo e é a forma recomendada de rodar o sistema aqui.

## 2. Ambiente

| | |
|---|---|
| SO / kernel | Ubuntu 26.04.1 LTS, kernel 7.0.0-43 (7.0.0-44 após um reboot) |
| Docker | 29.1.3, driver de armazenamento `overlayfs`, cgroup v2 com driver `systemd`, runc 1.4.0 |
| kind | v0.33.0 (a última versão na época); imagens de nó `kindest/node` v1.37.0 (padrão) e v1.34.0 |
| AppArmor | 5.0.2; LSMs ativos `lockdown,capability,landlock,yama,apparmor,bpf,ima,evm` |
| Agentes de segurança / de rede rodando | Um agente de segurança do host baseado em eBPF; Cloudflare WARP (`warp-svc`, `warp-taskbar`); `systemd-oomd` |
| Recursos do host | 31 GB de RAM (cerca de 20 GB livres), 65.536 watches / 1.024 instâncias de inotify |
| Config do cluster | `kind/cluster-config.yaml`: `disableDefaultCNI: true`, `podSubnet: 192.168.0.0/16`, um nó com o label `ingress-ready`, portas 80/443 do host |

## 3. Sintomas

Houve duas formas distintas.

**(a) O nó nunca inicia.** O `kind create cluster` para em "Preparing nodes" com:

```
✗ Preparing nodes 📦
ERROR: failed to create cluster: could not find a log line that matches
"Reached target .*Multi-User System.*|detected cgroup v1"
```

Com `--retain`, o log do contêiner do nó termina logo depois de `INFO: setting iptables to detected mode: nft`; o `docker inspect` mostra código de saída **137**, `OOMKilled=false`, sem texto de erro. Rodar o `kindest/node` à mão com `docker run --privileged` morria do mesmo jeito, poucas linhas depois de `making mounts shared`.

**(b) O nó inicia e depois o kubelet é morto.** O cluster subia, mas dentro do nó:

```
kubelet.service: Main process exited, code=killed, status=9/KILL
kubelet.service: Failed with result 'signal'.
... Scheduled restart job, restart counter is at 294 ... 296 ... 329
```

O nó ficava `NotReady`, e o CoreDNS e os pods do Calico ficavam `Pending`. Rodar o kubelet à mão dentro do nó (mesmos argumentos, fora do systemd) também terminava com saída 137 logo depois de registrar `Effective KubeletConfiguration`. O systemd reportava pico de memória do kubelet de 14,2 MB, então ele não estava crescendo antes de morrer.

## 4. Linha do tempo

Os horários não foram registrados com precisão; a ordem foi.

| # | O que aconteceu | Resultado |
|---|---|---|
| 1 | Vários `kind create`, nó v1.37.0 e v1.34.0, antes de qualquer reboot | Forma (a) todas as vezes |
| 2 | Diagnósticos (§5): OOM, inotify, opções de seccomp/AppArmor, iptables, `dmesg` | Nada encontrado; sem mudança |
| 3 | O desenvolvedor removeu a rede `kind` do Docker | Forma (a) de novo |
| 4 | O desenvolvedor reiniciou o daemon do Docker (`sudo systemctl restart docker`) | Forma (a) de novo |
| 5 | **Reboot**, Cloudflare WARP desconectado | O `kind create` **funcionou** — e então a forma (b), mais de 294 reinícios do kubelet |
| 6 | Nó v1.34.0 | Forma (a) |
| 7 | O desenvolvedor parou o serviço do WARP (`sudo systemctl stop warp-svc`) | Mais quatro tentativas: forma (a) todas as vezes |
| 8 | **Reboot** | O `kind create` **funcionou** — e então a forma (b), 329 reinícios depois de uns 7 minutos |
| 9 | Troca para o k3s (serviço do host, sem contêiner de nó) | Funcionou; expôs o problema de AppArmor do §6 |
| 10 | Cerca de 3 horas depois do último reboot: `kind` com um patch do containerd, um `kind` de controle sem ele, depois a config real do repositório, depois a instalação completa | **Tudo limpo** (§7) |
| 11 | **Dia seguinte, 01/12/2026** (máquina ligada há 9 h 11 min, k3s e seus 13 pods rodando): `kind create` com a configuração do repositório | **Falhou no primeiro estágio, toda vez** — 7 tentativas com dois nomes de cluster, inclusive com os pods do k3s reduzidos a zero (§7) |

Não há um padrão simples de tempo ligado. As execuções logo após reboot subiram mas perderam o kubelet; as do meio, entre reboots, nem subiram; as limpas vieram horas depois de um reboot.

## 5. Hipóteses e o que a evidência diz

| Hipótese | Como foi testada | Resultado | Status |
|---|---|---|---|
| Falta de memória | `OOMKilled=false`; host com cerca de 20 GB livres; cgroup do nó com `oom_kill 0` | Não é memória | Descartada |
| Limites de inotify | 65.536 / 1.024 (normais) | Não é a causa | Descartada |
| Versão da imagem do nó | v1.34.0 contra v1.37.0 | Mesma falha | Descartada |
| Rede Docker antiga | `docker network rm kind` | Sem mudança | Descartada |
| Estado do daemon do Docker | `systemctl restart docker` | Sem mudança | Descartada |
| seccomp / perfil AppArmor do contêiner do nó | `docker run` manual com `seccomp=unconfined` e `apparmor=unconfined` | Sem mudança | Descartada para a forma (a) |
| iptables / nft dentro do nó | `iptables-save \| sed \| iptables-restore` à mão, nft e legacy | Funciona isolado | Descartada como causa única |
| Cloudflare WARP | Desconectado, depois o serviço parado; em 2026-12-01 retestado com o WARP *Disconnected* (mais 3 tentativas de `kind create`) | Sem mudança: o `kind` continua falhando em ~2 s com o WARP desligado; e o `warp-svc` estava *ativo* no dia em que o `kind` funcionou | Não é a causa da falha do `kind` (mas veja §6: ele quebra o k3s) |
| Agente de segurança do host (eBPF) | Presente. Um trecho do journal tirado minutos depois de um reboot mostra o agente ainda conectando à nuvem (falhas de resolução de nome, depois "Connected directly", "ConnectToCloud successful") e **nenhum evento de bloqueio ou prevenção**. O console do agente, onde as detecções aparecem, não estava disponível | — | **Aberta: nem demonstrado, nem excluído.** Não há evidência de envolvimento |
| Perfil AppArmor empilhado | Encontrado no k3s (§6) | Real, mas **o `kind` não é afetado**: um cluster de controle sem nenhum patch funciona | Refutada para o `kind` |
| Nome do cluster (`fiap-games` é o que falhava em todas as primeiras execuções; as limpas usaram outros nomes) | Mesma config, só o nome mudou, alternando `repo-cfg` / `fiap-games` | Os dois falharam em 01/12/2026 | Descartada |
| Carga do host (k3s e seus 13 pods, carga média 18–20 em 12 CPUs) | Reduzi os pods do k3s a zero (carga caiu para ~5), repeti | Continuou falhando | Descartada |
| Morte no nível do kernel (AppArmor, seccomp, OOM killer) | `journalctl -k` nos segundos exatos de uma falha (legível sem `sudo` para membros de `adm`) | Só a troca de interfaces de rede do nó reiniciando; **nenhum** `apparmor="DENIED"` para o nó, nenhum OOM, nenhuma linha de seccomp | O kernel não registra |
| O Docker / containerd matou | `journalctl -u docker -u containerd` nos mesmos segundos | Eles só observam: o shim conecta e `shim disconnected` uns 0,5 s depois; nenhuma mensagem de "killing container" | Não foram eles (não registram morte) |
| Algo transitório no host | Falhas e sucessos se alternam sem um padrão único | Não dá para confirmar | **Aberta** |

## 6. Um problema real achado no caminho (k3s, não `kind`)

Ao migrar para o k3s, o `postgres` entrou em crash-loop (`could not signal for checkpoint: Permission denied`) e o `mongo` travou. O log do kernel mostrou o porquê:

```
apparmor="AUDIT"  operation="change_onexec" info="change_profile unprivileged unconfined converted to stacking"
                  profile="unconfined" comm="runc:[2:INIT]" target="cri-containerd.apparmor.d//&unconfined"
apparmor="DENIED" operation="signal" class="signal" profile="cri-containerd.apparmor.d"
                  comm="sh" signal=term peer="cri-containerd.apparmor.d//&unconfined"
```

Neste host, a troca de perfil do runc é convertida em uma *pilha* com `unconfined`; os processos do contêiner passam a carregar um rótulo que a regra de sinal do próprio perfil não reconhece, então **um processo não consegue sinalizar outro processo do mesmo contêiner** (`kill` falha, `gosu` pendura, o PostgreSQL não alcança o próprio checkpointer). O mesmo pod com `appArmorProfile: Unconfined` funciona. Por isso o chart tem a opção `global.appArmorUnconfined`. Isso **não** é a causa das falhas do `kind`: um nó do `kind` não aplica perfil AppArmor padrão, os pods dele rodam `unconfined`, e o `kill` funciona ali.

Um contêiner Docker comum também não é afetado (perfil `docker-default`). A falha separada no Docker — o `rabbitmq` como root morrendo com `eacces` em `/var/lib/rabbitmq/.erlang.cookie` — **não é explicada** por isso e continua sem explicação; rodar a imagem como o próprio usuário `rabbitmq` (`user: rabbitmq` com volume nomeado) a evita.

### O WARP também quebra a rede dos pods no k3s (verificado, 2026-12-01)

Com o Cloudflare WARP **Connected**, o cluster de demonstração do k3s perdeu todo o tráfego entre o nó e os pods: as probes falhavam com `no route to host` e dez dos 13 pods entraram em crash-loop. A causa é de roteamento: o WARP instala uma regra de política (`ip rule 219: not from all fwmark 0x100cf lookup 65743`) e uma tabela (`65743`) com muitas faixas privadas, então `ip route get 10.42.0.88` (um pod no `10.42.0.0/16` do k3s) resolvia para `dev CloudflareWARP` em vez de `cni0`. Depois de `warp-cli disconnect` a rota voltou para `cni0`, os pods se recuperaram (os três que caíram em CrashLoopBackOff precisaram de `rollout restart`) e o `scripts/smoke.sh` passou 21/21. Isso é separado da falha do `kind`: com o WARP desconectado, o `kind create` ainda falhou três vezes seguidas.

## 7. Estado atual, e o reteste de 01/12/2026

**30/11/2026, cerca de 3 horas depois do último reboot:** com o `kind/cluster-config.yaml` do próprio repositório (só as portas do host remapeadas, porque o k3s segurava a 80), Calico e o chart no modo `hostPort` padrão, os 13 pods ficaram `1/1 Running`, o kubelet teve 0 reinícios, e o `scripts/smoke.sh` passou **21/21** — regras de JWT do gateway, catálogo com cache Redis, avaliações no MongoDB, Prometheus e Grafana, e uma compra que atravessa o RabbitMQ até `Paid`. Um cluster de controle do `kind`, com e sem um patch `disable_apparmor` do containerd, se comportou de forma idêntica.

**01/12/2026, máquina ligada há 9 h 11 min, mesma config:** o `kind create` falha em "Preparing nodes", toda vez. Evidência capturada:

- O contêiner do nó sai com **137 em 0,84 s** (`StartedAt 21:14:19.99Z`, `FinishedAt 21:14:20.83Z`), `OOMKilled=false`; a política de reinício do Docker (`on-failure`) o reinicia, produzindo um laço `start` → `die exitCode=137` em menos de um segundo.
- O `journalctl -k` desses segundos só tem a troca de `veth ... entered disabled state` desse laço (e as linhas de AppArmor do k3s, sem relação): **nenhum log do kernel sobre a morte**.
- `journalctl -u docker -u containerd`: o shim conecta em `.004`, `shim disconnected` em `.544`; nenhum dos dois relata ter matado algo.
- O journal local do agente de segurança **não tem nenhuma entrada** nesses segundos (as únicas linhas dele no dia são a conexão com a nuvem às 13:34 e um `calling close` às 18:12:01, rotineiro). As detecções dele vão para o console do agente, que não estava disponível, então isso nem o implica nem o inocenta.
- Sete tentativas: nomes `fiap-games` e `repo-cfg`, com e sem os pods do k3s rodando. Todas falharam.

Um SIGKILL que o kernel, o Docker e o containerd não registram é compatível com um `kill` comum em espaço de usuário, ou com um caminho do kernel que não loga nada (um agente baseado em eBPF consegue sinalizar um processo sem deixar linha no log do kernel). **Esta investigação não consegue dizer qual dos dois**; por isso o agente de segurança continua em aberto, nem inocentado nem culpado.

**02/12/2026 — o que mudou depois, sem reabrir a investigação.** O `kind` **não foi testado de novo** desde 01/12: o sistema passou a ser verificado só no k3s, que não teve nenhuma falha de inicialização. A contagem de pods acima (13) é a da data: hoje são **14** (com o `notifications-api` local e o MongoDB, o Redis, o Prometheus, o Grafana e o Kong; 15 com a Lambda), e o `smoke.sh` passa **50/50** no k3s depois da fase 3 de segurança, junto com o `security-test.sh` (83 verificações, 0 achados). Nada disso foi repetido no `kind`, então o endurecimento da fase 2 e a fase 3 de segurança continuam **sem verificação no `kind`** (`SECURITY_REPORT.md` §6). Os testes automatizados (`scripts/test-all.sh`) não dependem de nenhum cluster: usam só o Docker, por Testcontainers, e portanto não são afetados por este incidente; o WARP, porém, atrapalha o pull das imagens deles, como atrapalha o do k3s.

## 8. Erros cometidos durante a investigação (mantidos para rastreabilidade)

1. **O agente foi descartado cedo demais.** Depois do achado do AppArmor ele foi chamado de "não envolvido"; esse achado explica só a negação no k3s, não as falhas do `kind`, então o agente não foi nem implicado nem inocentado.
2. **O mecanismo do AppArmor foi atribuído ao `kind` e à falha do RabbitMQ no Docker sem testar nenhum dos dois.** O cluster de controle refutou o primeiro; o perfil próprio do Docker refutou o segundo.
3. **Uma "causa raiz" foi anunciada antes de rodar um controle.** O controle (o mesmo `kind`, sem o patch) é o que mostrou que a hipótese estava errada.
4. **Foi afirmado um padrão de tempo ("logo depois de um reboot") que a linha do tempo não sustenta** (§4).

## 9. Se voltar — o que capturar

1. Mantenha o nó: `kind create cluster --retain`, depois `docker inspect <nó>` (`State.ExitCode`, `OOMKilled`) e `docker logs <nó>`.
2. Com `sudo`: `dmesg --ctime | grep -i -E 'apparmor|signal|killed|bpf'` e `journalctl -k --since "30 min ago"` logo depois de uma falha. Uma linha `apparmor="DENIED"` nomeia o perfil; **nenhuma linha com o processo morrendo mesmo assim aponta para longe do AppArmor** (por exemplo, para um agente baseado em eBPF).
3. Dentro do nó: `docker exec <nó> systemctl status kubelet`, `journalctl -u kubelet -n 80`.
4. Anote o **uptime** e se o WARP e o agente de segurança estão conectados. Consulte o console do agente atrás de detecções ou eventos de prevenção neste host nos horários exatos.
5. O `journalctl -k` é legível sem `sudo` para membros de `adm` (`id`), o que facilita capturar o log do kernel no momento da falha. Rode os dois controles baratos: `docker run --rm rabbitmq:3.13-alpine` (o caso do `eacces`) e um pod que faz `sleep 9 & kill $!` (o caso da sinalização).
6. Se houver uma segunda máquina, compare `lsb_release -a`, `uname -r`, `dpkg -l apparmor` e `docker run --rm alpine cat /proc/self/attr/current`.

## 10. Perguntas em aberto

- Por que só esta máquina, e por que funcionou por uma janela em 30/11/2026 e falha sob demanda no dia seguinte?
- O agente de segurança do host, ou qualquer outro agente instalado na máquina, está envolvido? (Só o console dele, ou uma segunda execução numa máquina sem ele, responde.)
- O que exatamente produziu o `SIGKILL` da forma (b)? Nenhum log desta investigação nomeia quem o enviou.
