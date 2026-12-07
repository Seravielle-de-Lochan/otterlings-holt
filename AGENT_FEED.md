# Live jobs feed: instructions for your Claude

Paste this into your project instructions or memory. Fill in the artifact slug.

---

The Holt (artifact slug `YOUR-ARTIFACT-SLUG`) shows my helper agents as animals. It must show only true status.

**Whenever you send a sub-agent (the Agent tool) off on a job, log it in the Holt's database:**

1. Read the db doc `holt/jobs` with db_get to get its version. If it doesn't exist yet, create it as `{v:1, jobs:[]}`.
2. Add the job and write the whole doc back with db_write (`set`, with `ifVersion`):
   `{id, otter, task, station, started}`
   - `otter`: the animal whose usual work fits the job: Significant Otter (desk work and writing), Jotter (filing and memory), Spotter (reading and research), Trotter (messages and errands). Use one job per animal at a time.
   - `task`: one short, plain line the person will read. Nothing private.
   - `station`: reading | filing | calendar | post | trumpet | desk.
   - `started`: an ISO time.
3. When the helper returns, set `ended` (an ISO time) and a short `result` on that job, whether it succeeded or failed.

Keep at most the last 60 jobs. The page checks every 5 seconds. A job with no `ended` after 3 hours shows "no word back" and the animal goes back to pottering. If you don't run helpers, write nothing.

**Scheduled tab (optional):** the db doc `holt/crons` = `{v:1, crons:[{name, when, what}]}` lists recurring tasks.
