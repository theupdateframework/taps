* TAP: 16
* Title: Snapshot Merkle Trees
* Version: 0
* Last-Modified: 26/12/2026
* Author: Marina Moore, Justin Cappos
* Type: Standardization
* Status: Draft
* Content-Type: markdown
* Created: 14/09/2020
* Requires: TAP-TBD (Transparency logging of metadata)
* +TUF-Version:
* +Post-History:

# Abstract

Snapshot metadata for repositories with a high number of targets
metadata files (through significant use of delegations), can become
prohibitively large. Due to the need to download the snapshot file on every
update cycle, very large snapshot metadata files can become a significant
overhead for TUF clients.

This TAP proposes a method for reducing the size of snapshot metadata a client
must download without significantly weakening the security properties of TUF.


# Motivation

For very large repositories, the snapshot metadata file could get very large.
This snapshot metadata file must be downloaded on every update cycle, and so
could significantly impact the metadata overhead. For example, if a repository
has 50,000,000 targets metadata files, the snapshot metadata will be about
380,000,000 bytes (https://docs.google.com/spreadsheets/d/18iwWnWvAAZ4In33EWJBgdAWVFE720B_z0eQlB4FpjNc/edit?ts=5ed7d6f4#gid=0).
For this reason, it is necessary to create a more scalable solution for snapshot
metadata that does not significantly impact the security properties of TUF.

We designed a new approach to snapshot that improves scalability while
achieving similar security properties to the existing snapshot metadata.
Using this new approach, a repository with 50,000,000 targets metadata files
would only require the user to download about 800 bytes of snapshot metadata (https://docs.google.com/spreadsheets/d/18iwWnWvAAZ4In33EWJBgdAWVFE720B_z0eQlB4FpjNc/edit?ts=5ed7d6f4#gid=924553486).


# Rationale

Snapshot metadata provides a consistent view of the repository in order to
protect against mix-and-match attacks and rollback attacks. In order to provide
these protections, snapshot metadata is responsible for keeping track of the
version number of each targets metadata file, ensuring that all targets downloaded are
from the same snapshot, and ensuring that no targets metadata file decreases its version
number (except in the case of fast forward attack recovery). Any new solution
we develop must provide these same protections.

A snapshot Merkle tree manages version information for each targets metadata
file by including this information in a leaf node for each targets metadata
file. By using a Merkle tree to store these nodes,
this proposal can cryptographically verify that different targets are from the
same snapshot by ensuring that the Merkle tree roots match. Due to the
properties of secure hash functions, any two leaves of a Merkle tree with the
same root are from the same tree.

A client that downloads only one leaf cannot check the rest of the tree. It
cannot tell whether a version number in another leaf has decreased, or whether
the repository shows a different tree to other clients. This proposal therefore
relies on the transparency log defined in TAP TBD (Transparency logging of metadata).
The repository records each snapshot metadata file, and so each Merkle root, in
a public log. Clients check that the root they use is logged, and monitors
download all nodes of each logged tree to ensure that no version numbers have
decreased between trees. This gives rollback protection without every client
having to store the version information for every targets metadata file.
Whether a client waits for the monitors' check before it uses a tree is an
[open question](#open-question-detection-or-prevention) in this draft.

Earlier drafts of this TAP gave both of these jobs to third-party auditors. The
protection against showing different trees to different clients is now
specified in TAP TBD (Transparency logging of metadata).

# Specification

This proposal replaces the list of targets metadata files in snapshot metadata
with the root of a Merkle tree, and adds a snapshot Merkle metadata file for
each targets metadata file. The repository generates these
snapshot Merkle metadata files by building a Merkle tree using all targets
metadata files and storing the path to each targets metadata file in the
snapshot Merkle metadata. The root of this Merkle tree is stored in snapshot
metadata to allow for client verification. The client uses the path stored in
the snapshot Merkle metadata for a targets metadata file, along
with the root of the Merkle tree, to ensure that metadata is from the given
Merkle tree. The details of these files and procedures are described in
this section.

![Diagram of snapshot Merkle tree](merkletap-1.jpg)

## Merkle tree generation

When the repository generates snapshot metadata, instead of putting the version
information for all targets metadata files into a single file, it instead uses the version
information to generate a Merkle tree.  Each targets metadata file's version information forms
a leaf of the tree, then these leaves are used to build a Merkle tree. The
internal nodes of a Merkle tree contain the hash of their child nodes. The exact
algorithm for generating this Merkle tree (ie the order of nodes in the hash,
how version information is encoded, etc.), is left to the implementer, but this
algorithm should be documented in a [POUF](https://github.com/theupdateframework/taps/blob/master/tap11.md)
so that implementations can be
compatible and correctly verify Merkle tree data. However, all implementations
should meet the following requirements:

* Leaf nodes must be unique. A unique identifier of the targets metadata – such as the
filepath, filename, or the hash of the content – must be included in the leaf data to ensure that no two leaf
node hashes are the same.
* The tree must be a Merkle tree. Each internal node must contain a hash that
includes both child nodes.

A [Merkle prefix tree](https://www.usenix.org/system/files/conference/usenixsecurity15/sec15-paper-melara.pdf)
is suggested as it allows for efficient updates and
non-membership proofs (so that the user can efficiently verify that a particular package
is not in the tree, preventing a DoS attack).

Once the Merkle tree is generated, the repository must create a snapshot Merkle
metadata file for each targets metadata file. This file must contain the leaf contents and
the path to the root of the Merkle tree. This path must contain the hashes of
nodes needed to reconstruct the tree during verification, including the leaf's
sibling (see diagram).
In addition the path should contain direction information so that the client
will know whether each listed node is a left or right sibling when reconstructing the
tree.

While the exact format will depend on the algorithm specified in a POUF,
each leaf must contain equivalent information to the version information
defined for snapshot metadata. We provide an example metadata format:

```
{ “leaf_contents”: {METAFILES},
  “merkle_path”: {INDEX:HASH}
  “path_directions”:{INDEX:DIR}
}
```

Where `METAFILES` is the version information as defined for snapshot metadata,
`INDEX` provides the ordering of nodes, `HASH` is the hash of the sibling node,
and `DIR` indicates whether the given node is a left or right sibling.

Alternatively, if using a Merkle prefix tree, the hash of the `METAPATH` can
be used as the location in the Merkle tree, with the version information in the
node. The Merkle path and path directions can then be provided with this version
information as the snapshot Merkle metadata file for each leaf.

## Snapshot

Snapshot metadata keeps its existing format, signatures and version number,
with one change. The following optional field will be added to snapshot
metadata. If this field is included, the client should use snapshot Merkle
metadata to verify updates:

```
("merkle_root": ROOT_HASH)
```

Where `ROOT_HASH` is the hash of the Merkle tree's root node.

When `merkle_root` is included, `meta` must be an empty object, because the
version information for each targets metadata file is in the leaves of the
Merkle tree. The snapshot metadata file therefore stays small. The repository
must publish a new version of snapshot metadata each time the Merkle tree
changes. Timestamp metadata is unchanged: it lists the snapshot metadata file
as it does today.

Note that snapshot Merkle metadata files do not need to be signed, because the
path information will be verified based on the Merkle root provided in snapshot
metadata, which is signed by the snapshot key. Removing these signatures will
provide additional space savings for clients.

Earlier drafts of this TAP stored `merkle_root` in timestamp metadata. Keeping
it in snapshot metadata gives each Merkle tree a version number, keeps the
snapshot key in use, and lets the transparency log of
TAP TBD (Transparency logging of metadata), which logs snapshot metadata,
cover the Merkle root without any change to that TAP.

Previous versions of snapshot Merkle metadata files using the current snapshot
key must remain available to clients and monitors. The repository may store
snapshot Merkle metadata files using consistent snapshots to facilitate
access to previous Merkle trees.

## Merkle tree verification

If a client sees the `merkle_root` field in snapshot metadata, they will use
the snapshot Merkle metadata to check version information. If this field is
present, the client will download the snapshot Merkle metadata file only for
the targets metadata the client is attempting to update. The client will verify the
snapshot Merkle metadata file by reconstructing the path through the Merkle tree
and comparing the computed root hash to the hash provided in snapshot metadata.
If the hashes do not match, the snapshot Merkle metadata is invalid. Otherwise,
the client will use the version information in the verified snapshot Merkle
metadata to proceed with the update.

For additional rollback protection, the client may download previous versions
of the snapshot Merkle metadata for the given targets metadata file. The client
should perform this check immediately after verifying the current Merkle tree. After verifying
these files, the client should compare the version information in the previous
Merkle trees to the information in the current Merkle tree to ensure that the
version numbers have never decreased. In order to allow for fast forward attack
recovery (discussed further in Security Analysis), the client should only
download previous versions whose root hashes were signed for with the same snapshot key.

## Transparency logging

A client that uses snapshot Merkle metadata sees only the leaves it downloads,
so it cannot tell whether other clients are given a different Merkle tree. This
protection is specified in TAP TBD (Transparency logging of metadata), and
not in this TAP.

A repository that includes `merkle_root` in snapshot metadata must enable
transparency logging as defined in that TAP. Each version of snapshot metadata,
and so each Merkle root, is then recorded in a public log, and clients verify
that the snapshot metadata is logged before they use its `merkle_root`. No
change to that TAP is needed, because the logged file is still snapshot
metadata.

That TAP also requires a log entry for each metadata file that snapshot lists
without a `sha256` hash. For that rule, a targets metadata file is listed by
snapshot if it has a leaf in the Merkle tree, and its hashes are those in the
leaf contents.

## Monitoring Merkle trees

Transparency logging records which Merkle roots were published, but it does not
check what is inside each tree. In order to ensure the validity of all targets
metadata version information in the Merkle tree, monitors (as defined in
TAP TBD (Transparency logging of metadata)) should validate the entire tree
each time a new snapshot metadata file is logged. Monitors should download
every snapshot Merkle file, verify the paths, check the root hash against the
hash provided in the logged snapshot metadata, and ensure that the version
information has not decreased for each leaf since the previous logged tree.
Alternatively, the repository may provide monitors with information about the
contents and ordering of leaf nodes so that the monitors can more efficiently
verify the entire tree. The repository should be one of these monitors.

A monitor should validate all versions of the Merkle tree signed by the
current snapshot key. For fast-forward attack recovery, the monitor should
not check for a rollback attack after the snapshot key has been replaced.
This means that a new monitor should check the Merkle trees signed with the
current snapshot keys before it relies on the current Merkle tree.

A monitor that finds a decreased version number, a leaf that does not verify
against the logged root, or a tree it cannot download should report it to the
repository, as that TAP describes for other evidence of misbehaviour.

Whether a client waits for this check before it uses a tree is not decided in
this draft. See the next section.

## Open question: detection or prevention

This draft does not yet decide whether a monitor's check happens after a tree
is published (detection), or must happen before a client uses the tree
(prevention). The options below are for discussion. The rest of this TAP is
written so that any of them can be adopted.

In every option, monitors perform the checks in [Monitoring Merkle
trees](#monitoring-merkle-trees), the repository logs each snapshot metadata
file, and clients keep their own rollback check for the targets metadata files
they have verified before.

### Option A: detection

Monitors check each tree after it is published. The repository does not wait
for them, and clients check only that snapshot metadata is logged.

* No metadata formats, keys or client steps are needed beyond those of
  TAP TBD (Transparency logging of metadata).
* Publishing is not delayed, and does not depend on monitors being available.
* A rollback of a targets metadata file that a client has not verified before
  is detected after publication. A client may install the rolled-back version
  before the repository can react. This is weaker than the existing
  specification, in which the client itself checks every version number listed
  in snapshot metadata.

### Option B: prevention

A client uses a Merkle tree only if a threshold of monitors has approved it.
Root metadata lists the monitors' keys and the threshold. A monitor approves a
tree by signing the version number of the snapshot metadata file and its
`merkle_root` after completing its checks, and the repository publishes these
approvals next to the snapshot metadata. The approvals could be signatures
stored with the snapshot metadata, or entries in the transparency log of
TAP TBD (Transparency logging of metadata) that clients verify in the same
way as other log entries.

* If a threshold of monitors is honest, clients have the same rollback
  protection as the existing specification.
* The repository cannot publish a new tree until enough monitors have checked
  it. For a very large tree this delays every update, including security
  fixes, and a monitor outage stops publishing. This was the limitation of the
  auditor signatures in earlier drafts of this TAP.
* This TAP would need to specify the monitor keys and threshold in root
  metadata, the format of an approval, and the client step that checks
  approvals.

### Option C: the repository chooses

Root metadata lists monitors and an approval threshold as in option B, but the
threshold may be zero. With a threshold of zero, clients behave as in option A.
With a higher threshold, clients behave as in option B.

* Each repository can balance publishing speed against rollback protection,
  and can change its choice in a new version of root metadata.
* Clients must implement both behaviours, and two repositories that both use
  this TAP can give different protection.
* This TAP would need the same additions as option B.

### Option D: waiting period

As in option A, monitors do not sign anything. A client uses a tree only after
its snapshot metadata has been in the log for a minimum time, which root
metadata sets. This gives monitors time to check the tree and the repository
time to replace its snapshot keys in root metadata, which clients update first.

* No monitor keys or approval format are needed.
* Every update, including security fixes, is delayed by the waiting period.
* The client needs a trustworthy time at which the snapshot metadata was
  logged, which TAP TBD (Transparency logging of metadata) would have to
  provide.
* A monitor that is slower than the waiting period gives no protection.

## Garbage collection

When a threshold of snapshot keys are revoked and replaced, the repository no
longer needs to store snapshot Merkle files signed by the previous snapshot
keys. Replacing the snapshot keys is an opportunity for fast forward attack
recovery, and so all version information from before the replacement is no
longer valid. At this point, the repository may garbage collect all snapshot
Merkle metadata files.

# Security Analysis

This proposal impacts the snapshot metadata, so this section will discuss the
attacks that are mitigated by snapshot metadata in TUF.

## Rollback attack

A rollback attack provides a client with an old, previously valid view of
the repository. Using this attack, an attacker could convince a client to
install a version from before a security patch was released.

TUF currently protects against rollback attacks by checking the current time
signed by timestamp and ensuring that no version information provided by
snapshot has decreased since the last update. With both of these protections,
a client that has a copy of trusted metadata is secure against a rollback
attack to any version released
before the previous update cycle, even if the timestamp and snapshot keys
are compromised.

Using snapshot Merkle trees, rollback attacks are prevented by client
verification and detected by monitors. If no keys are compromised, the snapshot
keys protect against a rollback attack by ensuring a valid snapshot Merkle
tree, and the client's existing rollback check on the version number of
snapshot metadata prevents a return to an older tree. If the timestamp and
snapshot keys are compromised, the client verification of previous Merkle trees
provides rollback protection for the individual targets metadata files that are
verified. However, if the attacker controls the repository and these keys, they
may provide malicious previous Merkle trees. For rollback protection across the
whole tree, clients rely on the transparency log and its monitors. Every
snapshot metadata file that a client accepts is logged, so the attacker cannot
give a client a Merkle root that is hidden from monitors. Monitors store the
previous version of all leaves, and will detect when a version number decreases
in a new Merkle tree.

How much protection this gives depends on the [open
question](#open-question-detection-or-prevention) above. Without transparency
logging and monitors, a client is vulnerable to rollback attacks on targets
metadata files it has not verified before when an attacker controls the
timestamp and snapshot keys.

With detection (option A), such a rollback is recorded publicly and detected by
monitors, but it is not blocked before the client uses the tree. This is weaker
than the existing TUF specification. A waiting period (option D) narrows that
window but does not close it.

With prevention (option B, or option C with a threshold above zero), a client
that checks for monitor approval will not install the rolled-back version as
long as a threshold of monitors is honest. The client then has the same
rollback protection as the existing TUF specification.

## Fast forward attack

If an attacker is able to compromise the timestamp and snapshot keys, they may
arbitrarily increase the version number of a target in the snapshot Merkle
metadata. If
they increase it to a sufficiently large number (say the maximum integer value),
the client will not accept any future version of the target as the version
number will be below the previous version.

In the current specification, repositories can recover from a fast forward
attack by replacing a threshold of timestamp or snapshot keys. If the client
sees that a threshold of these keys were replaced, it deletes the currently
trusted version information.

Snapshot Merkle trees also reset snapshot information after a replacement of
a threshold of snapshot keys in order to recover from fast forward attacks.
Monitors and clients should not check version information from before a
snapshot key replacement when verifying the Merkle tree.
TAP TBD (Transparency logging of metadata) has further rules for a
repository that resets version numbers.

Thus, fast forward attack recovery with snapshot Merkle trees is the same
as in the existing specification, but must be performed by both clients and
monitors.

## Mix and match attack

In a mix and match attack, an attacker combines images from the current
snapshot with images from other snapshots, potentially introducing
vulnerabilities.

Currently, TUF protects against mix and match attacks by providing a snapshot
metadata file that contains all targets metadata files available on the
repository. Therefore, a mix and match attack is only possible in an
attacker is able to compromise the timestamp and snapshot keys to create
a malicious snapshot metadata file.

A snapshot Merkle tree prevents mix and match attacks by ensuring that all
targets files installed come from the same snapshot Merkle tree. If all targets
have version information in the same snapshot Merkle tree, the properties of
secure hash functions ensure that these versions were part of the same snapshot.
As in the existing specification, a mix and match attack would be possible
if an attacker was able to replace the snapshot Merkle tree using compromised
timestamp and snapshot keys.

Snapshot Merkle trees provide the same protection against mix and match attacks
as the existing specification.

## Split view

An attacker who holds the timestamp and snapshot keys could sign one Merkle
tree for most clients and a different one for a chosen client. Each client
would see a valid tree. This TAP does not address that attack. It is addressed
by TAP TBD (Transparency logging of metadata), which this TAP requires:
every snapshot metadata file that a client accepts is in a public log, so the
second tree is visible to monitors.


# Backwards Compatibility

This TAP is not backwards compatible. The following table describes
compatibility for clients and repositories.

| Parties that support snapshot Merkle trees | Result |
| ------------------------------------------ | ------ |
| Client and repository support this TAP | Client and repository are compatible |
| Client supports this TAP, but repository does not | Client and repository are compatible. The snapshot metadata provided by the repository will never contain the `merkle_root` field, and so the client will not look for snapshot Merkle metadata. |
| Repository supports this TAP, but client does not | Client and repository are not compatible. If the repository uses snapshot Merkle metadata, snapshot metadata no longer lists the targets metadata files, and the client will not use the `merkle_root` field. |
| Neither client nor repository supports this TAP | Client and repository are compatible |

# Augmented Reference Implementation

* https://github.com/theupdateframework/python-tuf/pull/1113/
* https://github.com/znewman01/scalingsnapshots/blob/main/sssim/src/authenticator/merkle.rs

Both predate this revision of the TAP.

# Copyright

This document has been placed in the public domain.
