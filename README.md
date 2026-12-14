# Car Lyrics 0.3.10 — ID8 (experimental source repository)
 
Independent single-application source catalog based on AQ_MGU, commit
538cedbcd2cd3e34ed2ea653756b1ba423c90835:
https://github.com/tiraUnderCode23/AQ_MGU/tree/538cedbcd2cd3e34ed2ea653756b1ba423c90835

Original Car Lyrics by Aref and ID8 port by AQ_MGU contributors. All original
files in the selected source paths are unmodified, with their respective
licenses and notices retained. No BMW SDK or firmware is included.

The only catalog changes are:
- mguHmi: ["ID8"]
- build.args: ["{id}", "--target-hmi", "ID8"]

This addresses the MainApp family ambiguity reported by the user's MGU updater.
The existing build script accepts the explicit flag and omits the ID7-only
home-screen widget when targeting ID8. The on-unit updater must supply the
SDK donor. The original app version remains 0.3.10.

Validation: selected upstream Git blobs matched their SHA-1 and size; catalog
paths and explicit target selection checked locally. No BMW hardware build,
installation, or live testing has been performed.

GitHub source: upload this folder's contents (not its parent) to the root
of a new repository. Add that repository as a separate GitHub source with
channel branch:main. Do not remove AQ_MGU or replace existing components.
Select only Car Lyrics from the new source. If the Store indicates a conflict
or plans to change shared components, stop and review.

Offline USB: on a compatible stick, copy this folder to
mgu-repo/car-lyrics-id8/ so mgu-repo.json is inside that folder. Insert with
the car parked, open the Store USB/source list, and select only Car Lyrics.
The Store may restart running apps for installation and may need a head-unit
restart. Stop if any unexpected dependency changes are proposed. No guarantee
of on-vehicle compatibility or installation success.
