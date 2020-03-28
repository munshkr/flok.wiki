To add new Web or *local* languages to Flok's Web client, you should:

* Add the new dependency on the `web` package:

```
cd packages/web
yarn add my-lang
```

* Include the target of the language in the [`LOCAL_TARGETS`](https://github.com/munshkr/flok/blob/1500354b0e84d72a0670c984b13cd198255a7c13/packages/web/components/Session.tsx#L11) constant in Session component

* Add the corresponding evaluation routine in [`Session.evaluateLocalCode`](https://github.com/munshkr/flok/blob/1500354b0e84d72a0670c984b13cd198255a7c13/packages/web/components/Session.tsx#L139-L147) for your language. You need to insert a new case for the target of your language.