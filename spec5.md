# bucket, build 5: object storage on Ceph

Status: scope, interfaces and final test are fixed, 2026-12-19. Details follow from `LESSONS4.md`.

An add-on for [`Bucket`](https://github.com/kermanich/design/blob/main/base-resources/bucket.md) with the classes `dev`, `external` and `production`. It also offers `Volume` class `replicated` on Ceph block devices, because the owner decided against a second storage engine (DRBD).

## 1. Scope

**In:** the signing proxy, `dev` on Versity Gateway, `external` for any S3 service, Ceph with monitors, managers, disks and gateways, block devices for `Volume`, replacing a disk, losing and adding a machine, a copy of a bucket to another place.
**Out:** erasure coding, RustFS, object lock, migration between classes, Ceph major upgrades, more than one zone.

## 2. Build order, so that something useful exists early

1. Proxy plus `external`. Backups of every other part can start now.
2. `dev`.
3. Ceph.
4. Block devices for `Volume`.

## 3. The proxy

A small stateless Rust program on each node that runs a user of a bucket. It checks our signature, verb and prefix, refuses everything outside the contract, and signs again for the engine.

- Contract in this build: get, head, put, delete, list, multipart, conditional put, versions, presigned links.
- Programs fetch short-lived keys from their node. The proxy holds no master key.
- Checksums are verified on the way in and out. Nothing is confirmed before the engine has confirmed it.
- Streams, not buffers: 64 KiB per request, at most 64 MiB in total.

## 4. Ceph

- The previous major version, 20.2, pinned by digest, run by our controller. No cephadm, no Rook.
- Three monitors as a `StatefulService` with an address that never changes; two managers; one storage daemon per raw `local` volume; two gateways as a `Service`.
- Three copies, `min_size 2`. These two numbers can never be set lower, not even by hand through our tools.
- **Before every stop or removal Ceph is asked** (`ok-to-stop`, `safe-to-destroy`). No answer means no.
- A disk that is silent is marked out after 10 minutes, but at most one machine's disks at a time.
- The plan warns at 85% × (n−1)/n of the space. New buckets are refused at 85%.

**Memory on the test machine.** Normal size is 14–22 GiB for each of three machines. On a host with 64 GB we set `osd_memory_target` to 1.5 GiB and use two small disks per VM, about 6–7 GiB per VM *(estimate)*. **That is below Ceph's recommendation.** It is good enough to test failure and repair, but not speed. The class shows "below recommended size" and cannot be marked `production` with it.

## 5. `Volume` class `replicated`

- A block device per volume, with an exclusive lock, mounted by the node agent through the kernel client.
- **Cut-off:** the old node's client is put on Ceph's blocklist, and only a confirmed entry counts as proof. The entry names exactly that client and stays for five years. After a restart the machine is a new client.
- Encryption above Ceph, as for local volumes.
- Snapshots and backup to a `Bucket` in another place.

## 6. What may depend on it

Ceph starts from images in the installation bundle and needs only core, node, local volumes and secrets. It must never need `Registry`, `Postgres`, or a `Bucket`. The plan refuses a circle.

A backup in the same cluster protects against mistakes and not against losing the cluster. So `copyTo` an `external` bucket is part of this build, and `status` shows which buckets have no copy elsewhere.

## 7. Operations

| Operation | Effect | Loses |
|---|---|---|
| `replace-disk`, `drain-machine`, `add-disk` | claim that expires; acts | nothing |
| `undelete --at` | puts versions back on top | nothing |
| `verify` | reads and compares checksums | nothing |
| `purge` a bucket | 7 days without access, then delete | **data** |
| remove the cluster | refused while any bucket or volume exists | **data** |

## 8. Final test

On three VMs with two disks each, under constant load, with a program that keeps a checksum of everything confirmed:

1. Cut the power of one machine. No confirmed object is lost. Requests fail for less than 60 s *(target)*.
2. Destroy a disk, run `replace-disk`, wait for repair. Everything is readable.
3. Cut the power of all three at once, 10 times. Nothing confirmed is lost.
4. Flip bits on a disk. They are found and repaired, and no program ever receives wrong bytes.
5. A `replicated` volume moves to another machine after its node was cut off from the network. The old node cannot write any more.
6. Two clients do a conditional put at the same moment, 10,000 times. Exactly one wins each time.
7. Run the public `s3-tests` suite for the operations in the contract. Deviations are listed.

## 9. Prior art to read before coding

Rook's order of starting and upgrading, and its handling of monitors that lost their disk. The Ceph manual on blocklists and exclusive locks. Both for reading only. Record file and commit here.

## 10. Order of work and cut list

One agent, 8 hours, starting with the proxy. **Cut first:** `dev` on Versity, test 7, `undelete`. If Ceph does not pass test 1 by hour 6, it ships as a preview, and the other parts of build 5 use `external`.
**Never cut:** `external`, tests 1 and 3, asking Ceph before a stop.

Size: 7,000–9,000 lines including tests *(estimate)*. This is the part of build 5 most likely to slip.
