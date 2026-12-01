**English** · [Português](KIND_STARTUP_FAILURE.pt-BR.md)

# Incident report — `kind` would not start on the developer's machine

**Status: open — intermittent, cause unknown.** `kind` failed repeatedly on one corporate machine during Phase 3, worked for a window on 2026-11-30 with no change we can name, and **failed again, on demand, on 2026-12-01** (§7). A separate, real AppArmor problem was found along the way (it affects k3s, not `kind`). This report records what happened, what was ruled out, what was wrongly concluded at the time, and what to capture if it comes back. Decision records: [`notes.md`](../spec/notes.md) 103.

## 1. Summary

- **What failed:** `kind create cluster --config repos/orchestration/kind/cluster-config.yaml` either never booted its node, or booted it and then had the node's `kubelet` killed in a loop. The same `kind` worked on the developer's other machine (no longer reachable, so no comparison was possible).
- **What we know:** the symptom is a `SIGKILL` (exit 137) from something outside the container; it is not memory, not the node image version, not a stale Docker network, not the Docker daemon, not the cluster name, not host load. The kernel log, Docker and containerd record **no sender** (§7).
- **What we do not know:** *why* it happens, and *why it worked for a while*. Both are open.
- **Current state:** `kind` is **not reliable on this machine**. It worked on 2026-11-30 (13 pods healthy, `scripts/smoke.sh` 21/21) and fails every time on 2026-12-01 with the same config. k3s works throughout and is the recommended way to run the system here.

## 2. Environment

| | |
|---|---|
| OS / kernel | Ubuntu 26.04.1 LTS, kernel 7.0.0-43 (7.0.0-44 after a reboot) |
| Docker | 29.1.3, storage driver `overlayfs`, cgroup v2 with the `systemd` driver, runc 1.4.0 |
| kind | v0.33.0 (the latest release at the time); node images `kindest/node` v1.37.0 (default) and v1.34.0 |
| AppArmor | 5.0.2; active LSMs `lockdown,capability,landlock,yama,apparmor,bpf,ima,evm` |
| Corporate / network agents running | CrowdStrike Falcon sensor (`falcon-sensor-bpf`); Cloudflare WARP (`warp-svc`, `warp-taskbar`); `systemd-oomd` |
| Host resources | 31 GB RAM (about 20 GB free), 65,536 inotify watches / 1,024 instances |
| Cluster config | `kind/cluster-config.yaml`: `disableDefaultCNI: true`, `podSubnet: 192.168.0.0/16`, a node labelled `ingress-ready`, host ports 80/443 |

## 3. Symptoms

There were two distinct forms.

**(a) The node never boots.** `kind create cluster` stops at "Preparing nodes" with:

```
✗ Preparing nodes 📦
ERROR: failed to create cluster: could not find a log line that matches
"Reached target .*Multi-User System.*|detected cgroup v1"
```

With `--retain`, the node container's log ends right after `INFO: setting iptables to detected mode: nft`; `docker inspect` reports exit code **137**, `OOMKilled=false`, no error text. Running `kindest/node` by hand with `docker run --privileged` died the same way, a few lines after `making mounts shared`.

**(b) The node boots, then its kubelet is killed.** The cluster came up, but inside the node:

```
kubelet.service: Main process exited, code=killed, status=9/KILL
kubelet.service: Failed with result 'signal'.
... Scheduled restart job, restart counter is at 294 ... 296 ... 329
```

The node stayed `NotReady`, CoreDNS and the Calico pods stayed `Pending`. Running the kubelet by hand inside the node (same arguments, outside systemd) also ended in exit 137 right after logging `Effective KubeletConfiguration`. systemd reported a peak kubelet memory of 14.2 MB, so it was not growing before it died.

## 4. Timeline

Times are not recorded precisely; the order is.

| # | What happened | Result |
|---|---|---|
| 1 | Several `kind create` runs, node v1.37.0 and v1.34.0, before any reboot | Form (a) every time |
| 2 | Diagnostics (§5): OOM, inotify, seccomp/AppArmor options, iptables, `dmesg` | Nothing found; no change |
| 3 | The developer removed Docker's `kind` network | Form (a) again |
| 4 | The developer restarted the Docker daemon (`sudo systemctl restart docker`) | Form (a) again |
| 5 | **Reboot**, Cloudflare WARP disconnected | `kind create` **succeeded** — then form (b), 294+ kubelet restarts |
| 6 | Node v1.34.0 | Form (a) |
| 7 | Developer stopped the WARP service (`sudo systemctl stop warp-svc`) | Four more attempts: form (a) every time |
| 8 | **Reboot** | `kind create` **succeeded** — then form (b), 329 restarts after about 7 minutes |
| 9 | Switched to k3s (a host service, no node container) | Worked; exposed the AppArmor problem of §6 |
| 10 | About 3 hours after the last reboot: `kind` with a containerd patch, a control `kind` without it, then the repository's real config, then the full install | **All clean** (§7) |
| 11 | **Next day, 2026-12-01** (machine up 9 h 11 min, k3s and its 13 pods running): `kind create` with the repository's config | **Failed at stage 1, every time** — 7 attempts across two cluster names, including with the k3s pods scaled to zero (§7) |

There is no simple uptime pattern. Fresh-reboot runs booted but lost the kubelet; the runs between reboots did not boot at all; the clean runs came hours after a reboot. (An earlier version of `notes.md` 103 said the failures all happened shortly after a reboot. That was wrong and has been corrected.)

## 5. Hypotheses and what the evidence says

| Hypothesis | How it was tested | Result | Status |
|---|---|---|---|
| Out of memory | `OOMKilled=false`; host about 20 GB free; node cgroup `oom_kill 0` | Not memory | Ruled out |
| inotify limits | 65,536 / 1,024 (normal) | Not the cause | Ruled out |
| Node image version | v1.34.0 vs v1.37.0 | Same failure | Ruled out |
| Stale Docker network | `docker network rm kind` | No change | Ruled out |
| Docker daemon state | `systemctl restart docker` | No change | Ruled out |
| seccomp / AppArmor profile of the node container | Manual `docker run` with `seccomp=unconfined` and `apparmor=unconfined` | No change | Ruled out for form (a) |
| iptables / nft inside the node | `iptables-save \| sed \| iptables-restore` run by hand, nft and legacy | Works in isolation | Ruled out as a sole cause |
| Cloudflare WARP | Disconnected, then the service stopped; on 2026-12-01 re-tested with WARP *Disconnected* (3 more `kind create` attempts) | No change: `kind` still fails in ~2 s with WARP off; and `warp-svc` was *active* on the day `kind` worked | Not the cause of the `kind` failure (but see §6: it does break k3s) |
| CrowdStrike Falcon | Sensor present. A journal slice taken minutes after a reboot shows it still connecting to its cloud (name-resolution failures, then "Connected directly", "ConnectToCloud successful") and **no block or prevention event**. The vendor console, where detections appear, was not available | — | **Open: neither shown nor excluded.** No evidence it is involved |
| A stacked AppArmor profile | Found on k3s (§6) | Real, but **`kind` is unaffected**: a control cluster without any patch works | Refuted for `kind` |
| Cluster name (`fiap-games` is the failing one in every early run; the clean runs used other names) | Same config, only the name changed, alternating `repo-cfg` / `fiap-games` | Both failed on 2026-12-01 | Ruled out |
| Host load (k3s and its 13 pods, load average 18–20 on 12 CPUs) | Scaled the k3s pods to zero (load fell to ~5), retried | Still failed | Ruled out |
| Kernel-level kill (AppArmor, seccomp, OOM killer) | `journalctl -k` for the exact seconds of a failure (readable without `sudo` for members of `adm`) | Only network-interface churn from the node restarting; **no** `apparmor="DENIED"` for the node, no OOM, no seccomp line | Not logged by the kernel |
| Docker / containerd killed it | `journalctl -u docker -u containerd` for the same seconds | They only observe: the shim connects, then `shim disconnected` about 0.5 s later; no "killing container" message | Not them (they log no kill) |
| Something transient on the host | Failures and successes interleave with no single pattern | Cannot be confirmed | **Open** |

## 6. A real problem found on the way (k3s, not `kind`)

While moving to k3s, `postgres` crash-looped (`could not signal for checkpoint: Permission denied`) and `mongo` hung. The kernel log showed why:

```
apparmor="AUDIT"  operation="change_onexec" info="change_profile unprivileged unconfined converted to stacking"
                  profile="unconfined" comm="runc:[2:INIT]" target="cri-containerd.apparmor.d//&unconfined"
apparmor="DENIED" operation="signal" class="signal" profile="cri-containerd.apparmor.d"
                  comm="sh" signal=term peer="cri-containerd.apparmor.d//&unconfined"
```

On this host, runc's profile change is converted into a *stack* with `unconfined`; the container's processes then carry a label that its own profile's signal rule does not match, so **a process cannot signal another process in its own container** (`kill` fails, `gosu` hangs, PostgreSQL cannot reach its checkpointer). The same pod with `appArmorProfile: Unconfined` works. This is why the chart has the opt-in `global.appArmorUnconfined` value. It is **not** the cause of the `kind` failures: a `kind` node applies no default AppArmor profile, its pods run `unconfined`, and `kill` works there.

A plain Docker container is also unaffected (profile `docker-default`). The separate Docker failure — `rabbitmq` as root dying with `eacces` on `/var/lib/rabbitmq/.erlang.cookie` — is **not explained** by this and remains unexplained; running the image as its own `rabbitmq` user (`user: rabbitmq` with a named volume) avoids it.

### WARP also breaks k3s pod networking (verified, 2026-12-01)

With Cloudflare WARP **Connected**, the k3s demo cluster lost all pod-to-node traffic: probes failed with `no route to host` and ten of the 13 pods crash-looped. The cause is routing: WARP installs a policy rule (`ip rule 219: not from all fwmark 0x100cf lookup 65743`) and a table (`65743`) listing many private ranges, so `ip route get 10.42.0.88` (a pod in k3s's `10.42.0.0/16`) resolved to `dev CloudflareWARP` instead of `cni0`. After `warp-cli disconnect` the route returned to `cni0`, the pods recovered (the three that had hit CrashLoopBackOff needed a `rollout restart`), and `scripts/smoke.sh` passed 21/21. This is separate from the `kind` failure: with WARP disconnected, `kind create` still failed three times in a row.

## 7. Current state, and the re-test of 2026-12-01

**2026-11-30, about 3 hours after the last reboot:** with the repository's own `kind/cluster-config.yaml` (only the host ports remapped, because k3s held port 80), Calico and the chart in its default `hostPort` mode, all 13 pods were `1/1 Running`, the kubelet had 0 restarts, and `scripts/smoke.sh` passed **21/21** — gateway JWT rules, Redis-cached catalog, MongoDB reviews, Prometheus and Grafana, and a purchase that crosses RabbitMQ to `Paid`. A control `kind` cluster, with and without a `disable_apparmor` containerd patch, behaved identically.

**2026-12-01, machine up 9 h 11 min, same config:** `kind create` fails at "Preparing nodes", every time. Captured evidence:

- The node container exits **137 in 0.84 s** (`StartedAt 21:14:19.99Z`, `FinishedAt 21:14:20.83Z`), `OOMKilled=false`; Docker's restart policy (`on-failure`) then restarts it, producing a `start` → `die exitCode=137` loop within a second.
- `journalctl -k` for those seconds contains only the `veth ... entered disabled state` churn of that loop (and the unrelated k3s AppArmor lines): **no kernel log of the kill**.
- `journalctl -u docker -u containerd`: the shim connects at `.004`, `shim disconnected` at `.544`; neither reports killing anything.
- The Falcon sensor's local journal has **no entry** in those seconds (its only lines that day are the cloud connection at 13:34 and a `calling close` at 18:12:01, which is routine). Its detections go to the vendor console, which was not available, so this neither implicates nor clears it.
- Seven attempts: names `fiap-games` and `repo-cfg`, with and without the k3s pods running. All failed.

A SIGKILL that the kernel, Docker and containerd do not log is consistent with a plain user-space `kill`, or with a kernel path that logs nothing (an eBPF-based agent can signal a process without a kernel log line). **This investigation cannot tell which**; that is why the Falcon sensor stays open rather than cleared or blamed.

## 8. Mistakes made during the investigation (kept for traceability)

1. **The sensor was dismissed too early.** After the AppArmor finding it was called "not involved"; the AppArmor finding explains the k3s denial only, not the `kind` failures, so the sensor was neither implicated nor cleared.
2. **The AppArmor mechanism was attributed to `kind` and to Docker's RabbitMQ failure without testing either.** The control cluster disproved the first; Docker's own profile disproved the second.
3. **A "root cause" was announced before a control was run.** The control (same `kind`, no patch) is what showed the hypothesis was wrong.
4. **A time pattern was claimed ("right after a reboot") that the timeline does not support** (§4).

## 9. If it comes back — what to capture

1. Keep the node: `kind create cluster --retain`, then `docker inspect <node>` (`State.ExitCode`, `OOMKilled`) and `docker logs <node>`.
2. With `sudo`: `dmesg --ctime | grep -i -E 'apparmor|signal|killed|falcon'` and `journalctl -k --since "30 min ago"` right after a failure. An `apparmor="DENIED"` line names the profile; **no line while the process still dies points away from AppArmor** (for example to an eBPF-based agent).
3. Inside the node: `docker exec <node> systemctl status kubelet`, `journalctl -u kubelet -n 80`.
4. Note the **uptime** and whether WARP and the Falcon sensor are connected. Ask IT to check the sensor's console for detections or prevention events on this host at those exact times.
5. `journalctl -k` is readable without `sudo` for members of `adm` (`id`), which makes capturing the kernel log at the moment of failure easy. Run the two cheap controls: `docker run --rm rabbitmq:3.13-alpine` (the `eacces` case) and a pod that does `sleep 9 & kill $!` (the signalling case).
6. If a second machine is available, compare `lsb_release -a`, `uname -r`, `dpkg -l apparmor` and `docker run --rm alpine cat /proc/self/attr/current`.

## 10. Open questions

- Why only this machine, and why did it work for a window on 2026-11-30 and fail on demand the next day?
- Is the Falcon sensor, or anything else corporate, involved? (Only its console, or a second run on a machine without it, can answer.)
- What exactly produced the `SIGKILL` in form (b)? No log in this investigation names the sender.
