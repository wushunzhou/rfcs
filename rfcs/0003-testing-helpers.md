# RFC 0003: Testing helpers

- **Start Date:** 2020-02-01
- **Target Version:** 0.14
- **Reference Issues:** -
- **Original Issue:** [#3](https://github.com/moleculerjs/rfcs/issues/3)

## Summary

Create testing tools and helpers to make it easier to test Moleculer services, including broker setup, service mocking, event assertions, event waiting, and action call mocking.

## Motivation

Writing tests for Moleculer services currently requires repeated setup for creating brokers, registering stub services, waiting for emitted events, and mocking dependent calls. A built-in testing surface would make tests shorter, more consistent, and easier to maintain.

## Detailed design

### Creating broker for tests

`createBroker` is a helper which creates a `ServiceBroker` instance for testing. It disables the logger, adds test middlewares, and can register local mock services.

Base broker options are merged with the passed options.

```js
const { EventCatcher, MockingCalls } = require("moleculer").Testing;

{
    logger: false,
    test: true,
    middlewares: [
        EventCatcher,
        MockingCalls
    ]
}
```

Create a tester broker instance with default options.

```js
const { createBroker } = require("moleculer").Testing;

describe("Test", ()=> {
    const broker = createBroker();

    beforeAll(() => broker.start());
    afterAll(() => broker.stop());

    it("should create broker", () => {
    });
});
```

Create broker with custom broker options.

```js
const { createBroker } = require("moleculer").Testing;

describe("Test", ()=> {
    const broker = createBroker({
        nodeID: "node-100",
        metrics: {
            enabled: true
        }
    });

    beforeAll(() => broker.start());
    afterAll(() => broker.stop());

    it("should create broker", () => {
    });
});
```

Create broker with options and mocked services.

```js
const { createBroker } = require("moleculer").Testing;

describe("Test", ()=> {
    const postsListFn = jest.fn(async () => [1, 2, 3]);

    const broker = createBroker({
        nodeID: "node-100",
        metrics: {
            enabled: true
        }
    }, [
        {
            name: "posts",
            actions: {
                list: postsListFn
            }
        }
    ]);

    beforeAll(() => broker.start());
    afterAll(() => broker.stop());

    it("should create broker", async () => {
        const res = await broker.call("posts.list", { limit: 5 });

        expect(res).toEqual([1, 2, 3]);
        expect(postsListFn).toBeCalledTimes(1);
        const ctx = postsListFn.mock.calls[0][0];
        expect(ctx.params).toEqual({ limit: 5 });
    });
});
```

### Collect and wait for events

Add a testing middleware which wraps the `emit`, `broadcast`, and `broadcastLocal` methods and collects every call. Register assertion methods on the `ServiceBroker` instance.

Assertion methods:

- `broker.test.eventEmitted("posts.updated")`
- `broker.test.eventEmittedTimes("posts.updated")`
- `broker.test.eventEmittedWithParams("posts.updated", { postID: 5 })`

```js
const { EventCatcher } = require("moleculer").Testing;
```

The `createBroker` helper registers it as middleware automatically.

Wait for an emitted event.

```js
const { createBroker } = require("moleculer").Testing;

describe("Test", ()=> {
    const broker = createBroker();

    broker.createService({
        name: "posts",

        events: {
            async "posts.addedComment"(ctx) {
                await Promise.delay(1000);
                ctx.emit("posts.updated", { postID: ctx.params.postID });
            }
        }
    });

    beforeAll(() => broker.start());
    afterAll(() => broker.stop());

    it("should emit 'posts.updated'", async () => {
        broker.emit("posts.addComment", { postID: 5 });

        await broker.test.waitForEvent("posts.updated");
        expect(broker.test.eventEmitted("posts.updated")).toBe(true);
        expect(broker.test.eventEmittedTimes("posts.updated")).toBe(1);
        expect(broker.test.eventEmittedWithParams("posts.updated", { postID: 5 })).toBe(true);

        broker.test.clearEvents();
    });
});
```

### Mocking action calls

Add a testing middleware which wraps the `broker.call` method and collects every call. It can register mocked calls as well.

Mock functions:

- `broker.test.mockAction("users.get")`
- `.withParams({ id: 5 })`
- `.withMeta({})`
- `.returnValue({ id: 5, name: "John", email: "john@moleculer.services" })`

Assertion methods:

- `broker.test.actionCalled("users.get")`
- `broker.test.actionCalledTimes("users.get")`
- `broker.test.actionCalledWithParams("users.get", { id: 5 })`

```js
const { createBroker } = require("moleculer").Testing;

describe("Test", ()=> {
    const broker = createBroker();

    broker.createService({
        name: "posts",
        actions: {
            async get(ctx) {
                const post = this.posts[ctx.params.id];
                post.author = await ctx.call("users.get", { id: post.authorID });
                return post;
            }
        }
    });

    beforeAll(() => broker.start());
    afterAll(() => broker.stop());

    it("should resolve author of post", async () => {
        broker.test.mockAction("users.get").withParams({ id: 5 }).withMeta({}).returnValue({
            id: 5,
            name: "John",
            email: "john@moleculer.services"
        });

        const res = await broker.call("posts.get", { id: 2 });

        expect(res).toEqual({
            id: 2,
            title: "Post title",
            authorID: 5,
            author: {
                id: 5,
                name: "John",
                email: "john@moleculer.services"
            }
        });
        expect(broker.test.actionCalled("users.get")).toBe(true);
        expect(broker.test.actionCalledTimes("users.get")).toBe(1);
        expect(broker.test.actionCalledWithParams("users.get", { id: 5 })).toBe(true);

        broker.test.clearActions();
    });
});
```

## Drawbacks

- Adds framework-maintained testing APIs that must stay aligned with broker internals.
- Expands the supported surface area beyond the runtime behavior of services themselves.

## Alternatives

- Keep these helpers in userland packages.
- Continue stubbing broker methods and dependent services directly in each test suite.

## Adoption strategy

This proposal is additive. Existing test suites can keep their current setup and adopt the helpers incrementally where they reduce boilerplate.

## Unresolved questions

- Should `waitForEvent` support timeouts and param predicates?
- Should mocked actions support rejected promises and thrown errors?
- Should recorded events and action calls include timestamps and caller metadata?
