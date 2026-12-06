[![NPM version](https://badge.fury.io/js/bounded-queue.svg)](https://npmjs.org/package/bounded-queue)

# bounded-queue

> [!WARNING]
> **This package is deprecated and no longer maintained.**
> Use a Node.js [`Readable`](https://nodejs.org/api/stream.html#streamreadablefromiterable-options) stream instead, see [Alternative](#alternative).

## Alternative

What `bounded-queue` does is built into Node.js: a `Readable` stream reads ahead from the producer, up to `highWaterMark` items, while the consumer is busy.
No dependency is required.

Write the producer as an async generator, and consume the stream with `for await`:

```js
import {Readable} from 'node:stream';

/**
 * Producer
 */
async function* readRecords() {
  while (dbA.moreRecordsAvailable()) {
    yield await dbA.readRecord(); // expensive async read (produce) operation
  }
}

// Buffer a maximum of 3 records
const records = Readable.from(readRecords(), {highWaterMark: 3});

for await (const record of records) {
  // Consumer
  await dbB.writeRecord(record); // expensive async write (consume) operation
}
```

This is the equivalent of:

```js
await queue(3, () => {
  return dbA.moreRecordsAvailable() ? dbA.readRecord() : null;
}, record => {
  return dbB.writeRecord(record);
});
```

Differences, compared to `bounded-queue`:

- The end of the production is indicated by returning from the generator, instead of resolving `null`.
- If the consumer throws, the stream is destroyed and the producer is stopped.
  With `bounded-queue` the producer keeps running until the queue is full.
- If the producer throws, the error is thrown from the `for await` loop.

Other options:

- In the browser, or other runtimes without `node:stream`: a [`ReadableStream`](https://developer.mozilla.org/docs/Web/API/ReadableStream) with a `pull()` function and a `highWaterMark`.
- To run multiple consumers concurrently: [`p-map`](https://www.npmjs.com/package/p-map), or [`readable.map()`](https://nodejs.org/api/stream.html#readablemapfn-options) with the `concurrency` option.

The documentation below is kept for existing users.

`bounded-queue` helps solves the [producer–consumer problem](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem).

```mermaid
graph LR;
    P(Producer);
    B[bounded-queue];
    C(Consumer);
    P-- batched item -->B;
    B-- batched item -->C;
    style B fill:#99E,stroke:#333
```
The `bounded-queue` allows the producer and consumer to operate in 

# Introduction

Imagine you have to read records from a database and write those to another database.
A simple way to that move the records is to first read from database _A_ and sequentially write each record to database _B_.

```js
let batchNr = 0;
let items2produce = 10;

/**
 * Mockup database A, producer
 */
const dbA = {
    readRecord: async () => {
        ++batchNr;
        console.log("Producing batch #", batchNr);
        await new Promise(resolve => setTimeout(resolve, 100));
        console.log("Produced  batch #", batchNr);
        return batchNr;
    },
    moreRecordsAvailable: () => batchNr < items2produce
}

/**
 * Mockup database B, consumer
 */
const dbB = {
    async writeRecord(batchNr) {
        console.log("Consuming batch #", batchNr);
        await new Promise(resolve => setTimeout(resolve, 100));
        console.log("Consumed  batch #", batchNr);
    }
}

/**
 * Sequential conversion
 */
async function convertDatabaseRecords() {

    while(dbA.moreRecordsAvailable()) {
        const record = await dbA.readRecord();
        // Consumer
        await dbB.writeRecord(record); // expensive async write (consume) operation
    }
}

(async () => {
    console.time("no-queue");
    await convertDatabaseRecords();
    console.timeEnd("no-queue");
})();
```
In the previous example, we either read from database A, or write to database B. 
It would be faster if read from database A, while we write to database B, at the same time.
As `dbA.readRecord()` and dbB.readRecord()` are `async` functions, there is no need to introduce threading to accomplish that.  

The `bounded-queue` helps you with that. The following example uses `bounded-queue`, with a maximum of 3 queued records:

```js
import {queue} from 'bounded-queue';

let batchNr = 0;
let items2produce = 10;

/**
 * Mockup database A, producer
 */
const dbA = {
    readRecord: async () => {
        ++batchNr;
        console.log("Producing batch #", batchNr);
        await new Promise(resolve => setTimeout(resolve, 100));
        console.log("Produced  batch #", batchNr);
        return batchNr;
    },
    moreRecordsAvailable: () => batchNr < items2produce
}

/**
 * Mockup database B, consumer
 */
const dbB = {
    async writeRecord(batchNr) {
        console.log("Consuming batch #", batchNr);
        await new Promise(resolve => setTimeout(resolve, 100));
        console.log("Consumed  batch #", batchNr);
    }
}

/**
 * Conversion using bounded-queue
 */
async function convertDatabaseRecords() {

    await queue(3, () => {
        // Producer
        return dbA.moreRecordsAvailable() ? dbA.readRecord() : null; // expenive async read (produce) operation
    }, record => {
        // Consumer
        return dbB.writeRecord(record); // expensive async write (consume) operation
    });
}

(async () => {
    console.time("bounded-queue");
    await convertDatabaseRecords();
    console.timeEnd("bounded-queue");
})();
```
Using the bounded-queue, the conversion will complete in roughly half the time.

# Installation

```shell
npm install bounded-queue
```

# API Documentation

## BoundedQueue class

### Constructor
#### `constructor(maxQueueSize: number, producer: Producer<ItemType>, consumer: Consumer<ItemType>)`
- **Parameters:**
    - `maxQueueSize` (number): Maximum number of items that can be in the queue.
    - `producer` (Producer<ItemType>): A function that produces items to be added to the queue.
    - `consumer` (Consumer<ItemType>): A function that consumes items from the queue.
- **Description:** Initializes a new `BoundedQueue` instance with the specified `maxQueueSize`, `producer`, and `consumer`.

### Methods
#### `length(): number`
- **Description:** Returns the number of items currently in the queue.
- **Returns:** The number of items in the queue.

#### `run(): Promise<void>`
- **Description:** Initiates the asynchronous processing of items in the queue. It starts filling the queue with items produced by the `producer` function and concurrently consumes items using the `consumer` function.
- **Returns:** A Promise that resolves when all items have been produced and consumed.

### Example Usage
```javascript
import { queue } from 'your-module';

// Create and run a BoundedQueue with a maximum queue size of 10
queue(10, producer, consumer)
  .then(() => {
    console.log('Queue processing completed');
  })
  .catch((error) => {
    console.error('Error during queue processing:', error);
  });
```

## Classless usage

### queue() Function
#### `queue<ItemType>(maxQueueSize: number, producer: Producer<ItemType>, consumer: Consumer<ItemType>): Promise<void>`
- **Parameters:**
    - `maxQueueSize` (number): Maximum number of items that can be in the queue.
    - `producer` (Producer<ItemType>): A function that produces items to be added to the queue.
    - `consumer` (Consumer<ItemType>): A function that consumes items from the queue.
- **Description:** A convenience function for creating and running a `BoundedQueue` instance. It takes the same parameters as the `BoundedQueue` constructor and returns a Promise that resolves when all items have been produced and consumed.
- **Returns:** A Promise that resolves when all items have been produced and consumed. Resolving `null` indicated the end of the production.

### Example Usage
```javascript
import { queue } from 'your-module';

// Create and run a BoundedQueue with a maximum queue size of 10
queue(10, producer, consumer)
  .then(() => {
    console.log('Queue processing completed');
  })
  .catch((error) => {
    console.error('Error during queue processing:', error);
  });
```
