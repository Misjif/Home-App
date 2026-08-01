# Turning on sync between two phones (one-time, ~10 minutes)

Do this ONCE on either phone/computer. Then both phones just enter the same two values.

## 1. Create the free database
1. Go to **console.firebase.google.com** and sign in with a Google account.
2. **Create a project** → name it anything (e.g. `blackmoor`) → you can turn OFF Google Analytics → Create.
3. In the left sidebar: **Build → Realtime Database** → **Create Database**.
4. Pick any location. When asked about security rules, choose **Start in test mode** (we'll set the rules properly in the next step).
5. At the top of the Data tab you'll see your URL. It looks like:
   `https://blackmoor-default-rtdb.firebaseio.com`
   **Copy it.** That's the "Firebase database URL".

## 2. Set the rules
1. Realtime Database → **Rules** tab.
2. Replace what's there with exactly this, then **Publish**:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

Note: this makes the database readable/writable by anyone who knows the URL **and** your room code.
Your data here is a packing checklist and box photos — not sensitive — but keep the room code
unguessable and don't post the URL publicly. Test mode also expires after 30 days, which is why
you set the rules above manually.

## 3. Turn sync on — on BOTH phones
1. Open the app → tap the **☁️ Sync is off** bar near the top → **Set up**.
2. Paste the **Firebase database URL**.
3. Tap **🎲 Make a code** on the first phone (or type your own, e.g. `blackmoor-move-7fq2`).
4. Tap **Turn on sync**.
5. On the second phone, enter the **same URL and the same room code**, then Turn on sync.

That's it. The bar turns green and shows "Synced just now".

## What syncs
- Every checkbox: packing items, upkeep timers, inspection repairs
- Box photos and their item lists (each phone downloads photos it doesn't have)
- Home Binder notes

## What doesn't
- Which tab you're on, and your local "carried over" flags — those stay per-device on purpose.

## How it behaves
- Updates land within about 12 seconds, and immediately after you tap something.
- Work offline all you want; it merges when you're back on. Neither phone overwrites the other.
- Unchecking on one phone removes it on the other (it isn't re-added by the stale copy).
- If you both edit the SAME box's item list within the same few seconds, the later edit wins.
  Different boxes and different rooms never conflict.

## Turning it off
Sync bar → Settings → **Turn off**. Everything keeps working locally.
