# Unit Test Instructions

Run all unit tests from the repository root:

```sh
npm test
```

Run an individual test file:

```sh
npm test -- --runInBand src/__tests__/llm-gateway.test.ts
```

## Notes

- Requires Node.js ≥ 18 with `--experimental-vm-modules` flag for ESM + Jest
- Tests mock provider calls and do not require API credentials or make real network requests
