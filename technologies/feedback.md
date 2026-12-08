# Feedback

Every app gives its users a way to send feedback from inside the app.

## Rules for agents
- Put a "Send Feedback…" item in the same menu as the About item (`about.md`).
- Default channel: a Google Form behind the app's own UI. A native form posts to the form's `formResponse` URL; never show the Google page or open it in a browser. Collecting a message is not the product, so build no table, route or model for it.
- Ask for a message and an optional email, nothing else. Send the version and build with it (`about.md`) so a report traces to a commit. Anything more personal needs a note next to the form saying it goes to Google (`../principles/least-privilege.md`).
- If sending fails, say so and keep what the user typed.
- Prove it with one real submission and check every field arrived in the linked Sheet: a `no-cors` POST reports success even when an `entry.<id>` is wrong.
- A public repo may also link to its GitHub issues, pre-filled with the version and build, for users who have an account.

## Deviate when
The input drives the product or needs a reply inside the app, such as support tickets: model it properly. It must stay out of Google for legal reasons: use the product's own backend. A CLI or library has no menu: point to GitHub issues from `--help` and the README.

## Smells
No way to reach the developer from the app, a feedback item that opens Google in a browser, answers silently dropped by a wrong `entry.<id>`, an email or account id sent with no note saying where it goes.
