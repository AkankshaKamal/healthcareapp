# Clinic Appointment — Reference Solution

This is the **completed** version of the clinic appointment exercise: the Angular frontend and
the Express backend, wired together and working end to end.

Hand this out **after** the exercise. `docs/INTEGRATION_GAPS.md` is the full answer key — it
names every defect, the file, and the fix.

---

## What's in here

```
angular-13-login-registration-example-master/   Angular 13 frontend  (port 4200)
backpractise/backpractise/clinicappointment/    Express 5 backend    (port 8000)
docs/INTEGRATION_GAPS.md                        Answer key + design notes
```

`node_modules/` is not included. Run `npm install` in each project.

---

## Running it

You need two terminals.

**Terminal 1 — backend**

```bash
cd backpractise/backpractise/clinicappointment
npm install
npm start
```

Expect: `Clinic core backend server executing safely on port 8000`

**Terminal 2 — frontend**

```bash
cd angular-13-login-registration-example-master
npm install
npm start
```

Open <http://localhost:4200/>.

Node v16 and v22 both work. If `npm start` fails with
`node_modules/.bin/ng: Permission denied`, run `chmod +x node_modules/.bin/*`.

---

## About the included `.env`

A `.env` file ships with this bundle so the backend starts immediately.

> **Read this before using the no-show risk page.**
>
> The `GEMINI_API_KEY` in that file **has no quota left** — every call to it returns
> HTTP 429. The `/no-show-risk` page will show a quota error until you replace it.
>
> Get your own free key at <https://aistudio.google.com/app/apikey> and put it in
> `backpractise/backpractise/clinicappointment/.env`:
>
> ```
> GEMINI_API_KEY=your-own-key-here
> ```
>
> The `JWT_SECRET` in that file is shared across everyone holding this bundle. It signs login
> tokens. Replace it with your own before running this anywhere real:
>
> ```bash
> node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
> ```

`.env.example` documents every supported variable, including the optional `GEMINI_MODEL` and
`CORS_ORIGINS`.

---

## Trying it out

1. **Sign Up** with any email and a password of 6+ characters.
   (The four accounts already in `users.csv` have unknown passwords — register your own.)
2. **Login.** You should land back on Home with real counts on the tiles.
3. **Slots** — a table of real slots read from `data/slots.csv`.
4. **Book** — pick a slot, book it. It disappears from Slots. Booking it twice returns
   *"This slot is already booked."*
5. **Intake** — submit a form against an appointment reference such as `APT_1`.
6. **No-Show Risk** — needs a Gemini key with quota (see above).

To confirm the frontend really is talking to the backend: stop the backend and reload
`/slots`. You should see an error, **not** a table of fake doctors. The original code showed
`Dr. Sharma` and `Dr. Mehta` on failure, which is exactly what hid the fact that nothing was
connected.

---

## Data

There is no database. State lives in CSV files under
`backpractise/backpractise/clinicappointment/data/`, written in place. **Booking modifies
`slots.csv` and `appointments.csv`.** Back the folder up before a demo, or restore it with
`git checkout` if you version it.

`slots.csv` holds ~93,000 free slots dated 2015–2024, so `GET /api/slots` returns about
8.9 MB. The Slots table and the booking dropdown deliberately render only the first 100 and
say so on screen.

---

## The AI feature

`GET /api/no-show-risk` asks Gemini to rank upcoming appointments by the risk that the
patient does not attend, using `data/uk_private_clinic_no_show_2026.csv` (10,000 labelled rows).

Three columns are **withheld** from the model — `estimated_revenue_loss_gbp`,
`staff_idle_cost_gbp` and `slot_rebooked_flag` — because they are recorded *after* the patient
fails to attend and predict the outcome with 100% accuracy. Feeding them to a model produces a
perfect score and zero insight. See §3 of the answer key.
