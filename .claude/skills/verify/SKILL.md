---
name: verify
description: Run the Munch backend locally, drive the endpoints the iOS app calls, and build and test the app. Use to prove a change to this repo works.
---

# Verify

## Backend the app talks to

Needs `gh`, `uv`, `curl`, and free port 5001. Uses a fresh local SQLite database. `OPENAI_API_KEY` only has to be set for the server to import.

```bash
rm -rf /tmp/munch && gh repo clone yufanhao/munch-backend /tmp/munch -- -q
cd /tmp/munch/src
uv venv -q -p 3.10 .venv && uv pip install -q -p .venv -r requirements.txt
OPENAI_API_KEY=unused .venv/bin/flask --app app run --port 5001 > /tmp/munch/api.log 2>&1 &
API=$!
until curl -sf localhost:5001/ >/dev/null; do sleep 1; done
post() { curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' "localhost:5001/api/$1" -d "$2"; }
get() { curl -s -w ' [%{http_code}]\n' "localhost:5001/api/$1"; }

post users/ '{"username":"verify","password":"throwaway"}'
post restaurants/ '{"name":"Verify Diner","address":"1 Test St","image_url":"https://example.com/a.jpg"}'
post restaurants/1/food/ '{"name":"Fries","price":3.5,"category":"Sides","image_url":"https://example.com/f.jpg","initial_rating":4}'
post food/reviews/ '{"user_id":1,"food_id":1,"rating":5,"review":"crisp"}'
get restaurants/
get food/
get food/categories/
get food/1/reviews/
post payment/1/ '{"recipient_username":"friend","payment_amount":12.5,"message":"lunch"}'
```

Expect 2xx everywhere, the created rows in the reads, and a `payment_link`. Compare response fields with the `Codable` models when you change either side.

```bash
kill $API
```

Receipt scanning (`/api/receipts/`) needs a real OpenAI key and is not covered.

## iOS app (macOS with Xcode only)

These have not been run. Deployment target is iOS 18.2.

```sh
xcodebuild -project 'Munch!.xcodeproj' -scheme 'Munch!' -destination 'platform=iOS Simulator,name=<device>' build
xcodebuild -project 'Munch!.xcodeproj' -scheme 'Munch!' -destination 'platform=iOS Simulator,name=<device>' test
```

Then set `NetworkManager.mainUrl` to `http://127.0.0.1:5001/api`, run in the Simulator with the backend above still up, and walk the screen you changed. The test files are Xcode templates, so a passing `test` proves little.
