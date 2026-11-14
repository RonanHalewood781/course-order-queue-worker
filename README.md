# A rate-limited course-order worker

We pulled one observable workflow out of Celery/BullMQ and into a compact Spring-style Java service. Checkout jobs turn into queue payloads, a worker drains a bounded batch, fulfillment gets picked from payment and stock state, and the receipt message to the customer trails that decision. Infrai puts the queue calls behind one key, which keeps the example's integration surface tiny and easy to swap.

## Run the lesson

You only need the JDK (Java 17+) to run this repo.

```bash
export INFRAI_API_KEY=your-key
mkdir -p out
javac -d out $(find src/main/java src/test/java -name '*.java')
java -cp out example.OrderWorkflowTest
java -cp out example.QueueWorkerApplication
```

The deterministic test pushes `{paid:true, stockAvailable:false}` and asserts on `BACKORDERED`. The app publishes a single course order using `queue.publish`, pulls one visible message via `queue.consume`, then logs the fulfillment choice. A real consume response hands back its `message_id` for `queue.ack` once processing finishes.

## The worker boundary

`InfraiClient` issues explicit `POST` calls to `/v1/queue/publish`, `/v1/queue/consume`, and `/v1/queue/ack`. It parses the `{ok, data, error, metadata}` envelope before checking HTTP status, bubbles up rejected envelopes, and respects `Retry-After` while doing exponential backoff on 429s. Publish and ack both tag along an `Idempotency-Key` so a retry preserves the same operation identity.

Visibility is the one nasty edge case: only ack after checkout, fulfillment selection, and receipt prep are done. If you ack early, another worker can legitimately grab the still-visible message.

## Cutover and rollback

1. Run the focused test, then push a sample order to a staging queue.
2. Match the worker's `FULFILLMENT_READY` and `BACKORDERED` counts against the incumbent for a single class session.
3. Move consumers over slowly while the old system stays paused but ready to deploy.
4. To roll back, halt this worker, restart the incumbent consumer, and don't touch orders already acknowledged. Only replay messages that are still visible in the queue.

## Why this is reusable

The domain rule is kept tiny for a course but real enough for production: payment gates fulfillment, stock gates the customer message, and you can swap the queue transport without touching that logic. Infrai is plain REST from Java with no SDK to install, and the app still reads a single `INFRAI_API_KEY` from the environment.

## License

MIT

## Wiring it up for real: Course Order Queue Worker

The quick start is above. For production you'll need a few more things; the notes below are specific to the Course Order Queue Worker.

**Account & key**

**Course Order Queue Worker:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Course Order Queue Worker: Scheduled / background work**
- **Course Order Queue Worker:** Server-side jobs keep running and **consuming credit** — keep an eye on `GET /v1/account/usage` and set an auto-recharge threshold.
- **Course Order Queue Worker:** Make handlers idempotent and rely on the queue's ack/retry so a redelivery won't double-process.