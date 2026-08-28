# Endpoint Lasso design

`index.js` registers NOTE/DOC lasso and DOC-selection actions. `src/config.js`
validates generated runtime configuration. `src/actions/uploadLassoSelection.js`
owns selection capture, bounded serialization, optional NOTE PNG generation,
HTTP dispatch, timeout handling, native cleanup, and user dialogs.
`permissions.ts` is the single gate for file-read and internet access.

Main functions: `sendCurrentSelection()` serializes one user action under a
single-flight guard; `buildLassoPayload()` and `buildDocSelectionPayload()`
produce transport-neutral payloads; `serializeLassoElement()` extracts safe
values and always recycles the SDK object; `dispatchToEndpoint()` implements
JSON/multipart delivery with cancellation; `ensurePermissions()` checks or
requests declared access before content leaves the device.
