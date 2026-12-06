### Field notes from a daily KYC desk

I build onboarding flows, and most days FaceOnLive is part of the work. A user takes a selfie and photographs an ID. The service reads the document, checks liveness, and compares the face to the portrait. AML, PEP and sanctions screening runs on the same record.

I mostly handle passports, national IDs, driver licences and residence permits. I call it through the API, and I use the SDK in our web and mobile builds.

What I have learned so far:

- Liveness rejects a photo of a photo and screen replays reliably enough that I rarely think about it.
- Glare and cropped edges cause most of my retries. A better capture prompt helps more than any setting.
- Very old documents and dim rooms still cause trouble.
- Identical twins are a real edge case, so a person stays in the review queue.

I keep a running list of odd failures and what fixed them. Nothing fancy, just notes for whoever inherits the integration next.

The tool these notes are about: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=jm4teo26)