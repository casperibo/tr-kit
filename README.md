# tr-kit

> Türkiye'ye özel verileri doğrulamak ve biçimlendirmek için tek, tipli, bağımlılıksız TypeScript kütüphanesi.
> A single, typed, zero-dependency TypeScript library for Turkish locale data.

**Status: 🚧 In active development.** The API is not stable yet. Not published to npm yet.

## Why

Turkish developers rely on dozens of small, unmaintained, untyped packages for everyday tasks like validating a national ID or listing districts of a province. Results are inconsistent, and many tools silently break on the Turkish dotted/dotless "i" (İ/ı).

tr-kit brings all of this into one well-tested package that runs in the browser, Node, Deno and Bun.

## Planned features

| Module | Description | Status |
|---|---|---|
| `tckn` | Turkish national ID (TC Kimlik No) validation | Planned |
| `vkn` | Tax ID (Vergi Kimlik No) validation | Planned |
| `iban` | Turkish IBAN validation and formatting | Planned |
| `phone` | Phone number validation and formatting (+90) | Planned |
| `plate` | License plate validation and formatting | Planned |
| `postal` | Postal code validation | Planned |
| `address` | Province, district and neighborhood data | Planned |
| `text` | Correct Turkish upper/lower case, slugify, sorting | Planned |
| `currency` | Turkish lira formatting | Planned |

## Planned usage

```ts
import { isValidTckn, formatIban, toUpperTr, getDistricts } from "tr-kit";

isValidTckn("10000000146");           // true
formatIban("TR330006100519786457841326"); // "TR33 0006 1005 1978 6457 8413 26"
toUpperTr("istanbul");                // "İSTANBUL"
getDistricts("Antalya");              // ["Akseki", "Aksu", "Alanya", ...]
```

## Goals

- Zero dependencies
- Full TypeScript types
- Tree-shakeable modules
- High test coverage
- Bilingual docs (Turkish / English)

## Roadmap

1. Core validators (TCKN, VKN, IBAN, phone, plate)
2. Turkish text utilities
3. Address dataset with update scripts from official sources
4. First npm release
5. Adapters for Zod and React Hook Form
6. Python port

## Contributing

Issues and pull requests are welcome. Katkılarınızı bekliyoruz!

## License

MIT © casperibo
