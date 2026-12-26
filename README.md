# baldssl-fixtures

Test fixtures for [baldssl](https://github.com/BaDaaS/baldssl): certificates,
keys, and the outputs real OpenSSL binaries print for them. baldssl's tests
compare its output with these byte for byte.

baldssl does not clone this repository. Each release attaches one archive,
`baldssl-fixtures-<tag>.tar.gz`, built from the tagged tree, with its SHA-256
in `baldssl-fixtures-<tag>.tar.gz.sha256`. baldssl pins a tag and the archive's
SHA-256, and `make fixtures` downloads the archive, checks the hash, and
unpacks it into `tests/fixtures`.

## Layout

| Path                 | Contents                                                                                                               |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `acvp/ml-kem/`       | NIST ACVP ML-KEM vectors (`keyGen-FIPS203.json`, `encapDecap-FIPS203.json`), unchanged                                 |
| `acvp/ml-dsa/`       | NIST ACVP ML-DSA vectors (`keyGen-FIPS204.json`, `sigGen-FIPS204.json`, `sigVer-FIPS204.json`), unchanged              |
| `cases.txt`          | the `x509` argument sets every certificate is run with                                                                 |
| `cavp/drbg/`         | NIST CAVP HMAC_DRBG vectors (`HMAC_DRBG.rsp` of each mode of `drbgtestvectors.zip`), unchanged                         |
| `cavp/ecdsa/`        | NIST CAVP ECDSA vectors (`SigVer.rsp` and `SigGen.txt` of `186-4ecdsatestvectors.zip`), unchanged                      |
| `cavp/sha/`          | NIST CAVP SHA vectors (the 21 `.rsp` files of `shabytetestvectors.zip`), unchanged                                     |
| `cavp/sha3/`         | NIST CAVP SHA-3 vectors (the 12 `.rsp` files of `sha-3bytetestvectors.zip`), unchanged                                 |
| `cavp/shake/`        | NIST CAVP SHAKE vectors (the 8 `.rsp` files of `shakebytetestvectors.zip`), unchanged                                  |
| `ecdsa/`             | ECDSA signatures made by OpenSSL, for verification                                                                     |
| `ed25519/`           | OpenSSL\'s Ed25519 verdicts on the ed25519-speccheck edge cases, and its signatures                                    |
| `req/`               | How OpenSSL reads `req -subj`, and the requests it writes                                                              |
| `wycheproof/ml-kem/` | C2SP Wycheproof ML-KEM vectors (`mlkem_*_test.json`, `_encaps_`, `_keygen_seed_`, `_semi_expanded_decaps_`), unchanged |
| `wycheproof/ml-dsa/` | C2SP Wycheproof ML-DSA vectors (`mldsa_*_sign_seed_test.json`, `_sign_noseed_`, `_verify_`), unchanged                 |
| `wycheproof/eddsa/`  | C2SP Wycheproof EdDSA vectors (`ed25519_test.json`, `ed448_test.json`), unchanged                                      |
| `wycheproof/ecdsa/`  | C2SP Wycheproof ECDSA vectors, DER signatures, SHA-2 and SHA-3 (`ecdsa_<curve>_<hash>_test.json`), unchanged           |
| `x509-req/`          | The certificates `x509 -req` issues, per OpenSSL release line                                                          |
| `certs/`             | the certificates, PEM                                                                                                  |
| `golden/<p>/`        | OpenSSL's output for each certificate and case, per profile: `v30` (3.0), `v3` (3.5), `v4` (4.1)                       |
| `golden/<p>/VERSION` | the OpenSSL binary that produced that profile                                                                          |
| `keys/`              | key pairs OpenSSL generated, for the curve arithmetic                                                                  |

Every file is compared byte for byte, so `.gitattributes` turns off line-ending
conversion.

## Where the files come from

- `acvp/ml-dsa/*-FIPS204.json`: the `internalProjection.json` of `gen-val/json-files/ML-DSA-keyGen-FIPS204`, `ML-DSA-sigGen-FIPS204` and `ML-DSA-sigVer-FIPS204` in NIST's [ACVP-Server](https://github.com/usnistgov/ACVP-Server) at commit `3adf0837732eab0f801b387692b2db2166687208`, unchanged.
- `wycheproof/eddsa/ed25519_test.json` and `ed448_test.json`: the EdDSA files of `testvectors_v1` in [C2SP/wycheproof](https://github.com/C2SP/wycheproof) at commit `cb2308fa39a7451e03405ef4796d62dc9924d82d`, unchanged.
- `wycheproof/ecdsa/ecdsa_*.json`: the fifteen ECDSA files of `testvectors_v1` in [C2SP/wycheproof](https://github.com/C2SP/wycheproof) at commit `cb2308fa39a7451e03405ef4796d62dc9924d82d` for secp256r1, secp384r1, secp521r1 and secp256k1 with a SHA-2 or SHA-3 hash and a DER signature, unchanged. The IEEE P1363 (`_p1363_`), Bitcoin (`_bitcoin_`) and SHAKE files are left out.
- `wycheproof/ml-dsa/mldsa_*.json`: the nine ML-DSA files of `testvectors_v1` in [C2SP/wycheproof](https://github.com/C2SP/wycheproof) at commit `cb2308fa39a7451e03405ef4796d62dc9924d82d`, unchanged.
- `wycheproof/ml-kem/mlkem_*.json`: the twelve ML-KEM files of `testvectors_v1` in [C2SP/wycheproof](https://github.com/C2SP/wycheproof) at commit `cb2308fa39a7451e03405ef4796d62dc9924d82d`, unchanged.
- `acvp/ml-kem/keyGen-FIPS203.json` and `acvp/ml-kem/encapDecap-FIPS203.json`: the `internalProjection.json` of `gen-val/json-files/ML-KEM-keyGen-FIPS203` and `ML-KEM-encapDecap-FIPS203` in NIST's [ACVP-Server](https://github.com/usnistgov/ACVP-Server) at commit `3adf0837732eab0f801b387692b2db2166687208`, unchanged: the inputs and the expected results of FIPS 203's key generation, encapsulation, decapsulation and key checks.
- `cavp/ecdsa/SigVer.rsp` and `cavp/ecdsa/SigGen.txt`: from NIST's [`186-4ecdsatestvectors.zip`](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/digital-signatures), unchanged. `SigGen.txt`, not `SigGen.rsp`, because it also gives the private key and the nonce.
- `ecdsa/openssl-signatures.txt`: baldssl's `scripts/gen/ecdsa_signatures.py`.
- `req/text-<line>.txt`: baldssl's `scripts/gen-request-texts.py`, run with OpenSSL 3.0.22 (`v30`), 3.5.9 (`v3`) and 4.1.0 (`v4`).
- `x509-req/issued-<line>.txt`: baldssl's `scripts/gen-issued.py`, run with OpenSSL 3.0.22 (`v30`), 3.5.9 (`v3`) and 4.1.0 (`v4`).
- `req/subj-names.txt`, `req/requests.txt` and `req/certificates.txt`: baldssl's `scripts/gen-subj-names.py`, `scripts/gen-requests.py` and `scripts/gen-certificates.py`.
- `ed25519/`: baldssl's `scripts/gen-ed25519-vectors.py`, from the `cases.json` of [ed25519-speccheck](https://github.com/novifinancial/ed25519-speccheck) at commit `65519336fda7` (Chalkias, Garillot and Nikolaenko, [ePrint 2020/1244](https://eprint.iacr.org/2020/1244)).
- `cavp/sha/<hash>{ShortMsg,LongMsg,Monte}.rsp`: the 21 response files of NIST's byte-oriented [`shabytetestvectors.zip`](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/secure-hashing) (SHA-256 of the archive `929ef80b7b3418aca026643f6f248815913b60e01741a44bba9e118067f4c9b8`), for SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA-512/224 and SHA-512/256, unchanged (CRLF line endings included). The intermediate-value `.txt` files of the Monte Carlo test are left out.
- `cavp/sha3/SHA3_<d>{ShortMsg,LongMsg,Monte}.rsp` and `cavp/shake/SHAKE<n>{ShortMsg,LongMsg,VariableOut,Monte}.rsp`: the response files of NIST's byte-oriented [`sha-3bytetestvectors.zip`](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/secure-hashing) (SHA-256 `cd07701af2e47f5cc889d642528b4bf11f8b6eb55797c7307a96828ed8d8fc8c`) and `shakebytetestvectors.zip` (SHA-256 `debfebc3157b3ceea002b84ca38476420389a3bf7e97dc5f53ea4689a16de4c7`), unchanged (CRLF line endings included).
- `cavp/drbg/HMAC_DRBG_<mode>.rsp`: the `HMAC_DRBG.rsp` of `drbgvectors_no_reseed.zip`, `drbgvectors_pr_false.zip` and `drbgvectors_pr_true.zip`, inside NIST's [`drbgtestvectors.zip`](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/random-number-generators), unchanged.

- `certs/web-*.crt`: the chains six public web servers sent on 2026-12-18
  (`openssl s_client -showcerts`): letsencrypt.org, www.wikipedia.org,
  github.com, www.google.com, www.cloudflare.com and www.digicert.com, each
  numbered in the order the server sent it (1 is the server's own
  certificate), a certificate already in an earlier chain left out. They are
  real certificates, kept as they were sent, so that their `golden/` output
  checks baldssl against what CAs issue: Certificate Transparency
  timestamps, policies, Authority Information Access, RSA, EC and cross-signed
  roots. `scripts/gen/golden.sh --certs` keeps them.

baldssl's scripts write them, from real OpenSSL binaries, into baldssl's
`tests/fixtures`:

- `scripts/gen-golden.sh --certs <openssl>` writes `certs/` (with
  `scripts/gen-version-certs.py` for the `p256-version-*` certificates), and
  `scripts/gen-golden.sh <openssl-3.0> <openssl-3.5> <openssl-4.1>` writes
  `golden/`;
- `scripts/interop/keypairs.py` writes `keys/keypairs.txt`; its four `secp256k1` lines
  were added later, by the same script with the same OpenSSL (3.5.9), the
  other lines unchanged.

## Releasing a new set

1. In baldssl, regenerate the fixtures into `tests/fixtures`.
2. Copy them here (`rsync -a --delete <baldssl>/tests/fixtures/ ./` keeps this
   README, the `Makefile`, the licence and the workflow, which are not in
   `tests/fixtures`; check `git status` before committing).
3. Commit, then push a tag `vN`. The `release` workflow builds the archive
   (`make archive`) and publishes the release with the archive and its SHA-256.
4. In baldssl, set the new tag and SHA-256 in `tests/fixtures.version`.

`make archive` is deterministic with GNU tar: entries sorted by name, owner and
group 0, modification time 0, and gzip without a name or time stamp. The same
tree gives the same bytes.

## Licence

MIT, as baldssl.
