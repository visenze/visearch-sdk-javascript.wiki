# Migration from v4 to v5

The v5 SDK removes the dependency to `node-fetch` and `form-data`, both of which are natively supported in browser environments as well as Node.js 18 and newer.

- If you are using a supported environment version: no action required.
- If you are using an older environment version (e.g. Node.js 16 or before): import `node-fetch` and `form-data` libraries as needed.
