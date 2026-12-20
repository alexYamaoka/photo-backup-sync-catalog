# Design exercise: photo backup for 10 million users

> I have not built this. [Alice Calendar](../README.md) runs on one Mac for one person. This page is how I would approach the same problem at a much larger size, starting from what the small version taught me.

## The main idea

Keep the photo separate from the facts about it. Photos are large. Facts (owner, date, hash, status) are tiny. They need different storage and take different paths.

The small version already works this way: photos on a drive, facts in SQLite.

## Uploading one photo

```mermaid
sequenceDiagram
  participant P as Phone
  participant A as Upload API
  participant D as Metadata DB
  participant S as Object store
  participant Q as Queue
  participant W as Worker
  P->>A: 1. May I upload? (size, hash)
  A->>D: Save row: UPLOADING
  A-->>P: Temporary upload link
  P->>S: 2. Photo, in parts
  S-->>P: Got each part
  P->>A: All parts sent
  A->>S: Join the parts
  S->>Q: 3. New photo
  Q->>W: 4. Job
  W->>S: Read photo, check its hash
  W->>S: Save thumbnails
  W->>D: Mark row: READY
  W-->>Q: Done
```

Solid arrows are requests or messages. Dashed arrows are replies.

| Step | Goes in | Comes out | Row says |
|---|---|---|---|
| 1. Ask | Size and hash | Temporary upload link | `UPLOADING` |
| 2. Send | The photo, in parts | One complete photo in the store | `UPLOADING` |
| 3. Announce | "New photo" | A job in the queue | `UPLOADING` |
| 4. Process | The job and the photo | Checked photo, thumbnails, score | `READY` |

- **The photo never passes through the API.** The phone uploads straight to the object store, using a signed link that works for one photo and a short time.
- **Dropped connections are cheap.** The phone resends only the missing parts.
- **The commit point is the same idea as before.** The photo doesn't exist in the store until its parts are joined, just as a local copy doesn't exist until the rename.
- **The user waits only for steps 1 and 2.** The app shows the photo as "processing" until it is `READY`.

**Viewing** is a separate path. The app gets the list of photos from the API, then loads the images from a CDN, which keeps copies close to the user.

## When something fails

```mermaid
flowchart LR
  q[["Queue"]]
  w["Worker"]
  r[("Results saved,<br/>row marked READY")]
  d[["Dead-letter queue"]]
  q -->|"1. take job<br/>(hidden, not deleted)"| w
  w -->|"2. save"| r
  w -->|"3. done,<br/>delete the job"| q
  q -->|"failed 5 times"| d
```

The worker says "done" only after saving its results.

| What goes wrong | What happens |
|---|---|
| The worker crashes halfway | No "done" arrives, so the job reappears after a timeout and another worker takes it |
| The worker crashes after saving, before "done" | The job runs twice |
| A broken photo fails every time | After a few tries it moves to a dead-letter queue for someone to look at |
| A sudden rush of uploads | The queue grows and photos take longer to be `READY`, but they are already stored, so none are lost |
| The upload never finishes, or its "new photo" message is lost | A regular sweep finds rows stuck on `UPLOADING`, then queues the photo again or cleans up |

Running a job twice has to be harmless. Thumbnails are named by the photo's hash, so a second run replaces a file with an identical one, and marking a row `READY` twice changes nothing.

## Checking photos after they are stored

Alice Calendar checks a copy when it is made, but not again later. At this size that isn't enough, because in a large fleet some drives fail every day.

```mermaid
flowchart LR
  read["Read a stored photo,<br/>on a schedule"]
  same{"Same hash as<br/>when it was saved?"}
  ok["Next photo"]
  find["Find a copy that<br/>still matches"]
  fix["Repair from it"]
  read --> same
  same -->|yes| ok
  same -->|"no, or missing"| find --> fix
```

This is called scrubbing. The hash finds the damage, and a second copy (or the repair pieces described below) fixes it. The replacement has to match the saved hash too, or the repair would spread the problem.

## The numbers behind the choices

These are assumptions for the exercise: each user adds 1 GB a month, photos average 10 MB, each row is 1 KB, and a worker needs 2 seconds per photo. Results are averages, and busy hours would be several times higher.

| Estimate | Result | What it decides |
|---|---|---|
| 10M users × 1 GB | 10 PB a month, about 4 GB every second | Photos must skip the API servers |
| 10 PB ÷ 10 MB | 1 billion photos a month, about 390 a second | Processing has to be spread over many workers |
| 1 billion rows × 1 KB | About 1 TB of new rows a month | One database could take the writes but would outgrow one machine, so split it by user |
| 390 a second × 2 seconds | About 780 jobs running at once | Workers must scale up and down with the queue |
| Three full copies of 10 PB | 30 PB for each month of photos | Use erasure coding for older photos: at 1.5×, about 15 PB |

**Erasure coding** splits a photo into pieces and adds repair pieces. With 6 data pieces and 3 repair pieces, any 6 of the 9 can rebuild it.

## What this leaves out

Sharing, deleting photos, running in several regions, and cost. Each would change the design.
