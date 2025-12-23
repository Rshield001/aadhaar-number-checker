# Aadhaar number format and Verhoeff checksum validator (runs in your browser)

Catch mistyped Aadhaar numbers at the form, before an eKYC call is spent on them.

## Background

A twelve digit Aadhaar number carries a Verhoeff check digit, which catches every single-digit typo and almost every swap of neighbouring digits. Checking it in the browser or on the server takes microseconds and saves a failed verification request. It says nothing about whether the number was ever issued.

## Example

The logic lives in `src/core.js` and has no DOM dependency, so you can import it into your own page or bundler too:

```js
import { validateAadhaar } from "./src/core.js";

const result = validateAadhaar("2341 2341 2346");
console.log(result);
```

## Usage

Open `index.html` through any static server. ES modules do not load from `file://`, so from the repository folder:

```bash
cd aadhaar-number-checker
python -m http.server 8000
# then open http://localhost:8000
```

Everything runs in the browser and nothing is uploaded. To host it, publish the repo with GitHub Pages (Settings, Pages, deploy from the main branch).

## What it does

- Strips spaces and dashes, then requires exactly 12 digits.
- Rejects numbers that start with 0 or 1, which are not issued.
- Runs the Verhoeff check with the usual multiplication, permutation and inverse tables.
- Also exposes the Verhoeff routines on their own, plus a masking helper for logs (XXXX XXXX 1234).

## What it does not do

- A passing number is well formed, not issued. Confirming a real Aadhaar needs the official verification services.
- Storing and processing Aadhaar numbers is regulated in India. Mask them in logs and check what you are allowed to keep.

## Contributing

Run `node --test`. The cases in `test/cases.json` come from published examples where those exist and from hand-checked values otherwise.

## Going further

For checks that go past the number, such as reading the card and matching its photo to a selfie, FaceOnLive offers ID document recognition and face recognition SDKs.

[FaceOnLive](https://faceonlive.com) · [GitHub](https://github.com/FaceOnLive)

## License

MIT, see [LICENSE](LICENSE).
