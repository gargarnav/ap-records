# AP-20: twenty primes in arithmetic progression, 31 digits

```
(679100631 + 7264604·n)·59# + 21347,   n = 0, 1, ..., 19
```

Twenty primes in arithmetic progression, each with 31 digits. Here 59# is the product of all primes up to 59
(the primorial). The common difference is 7264604·59#.

- **Found:** 1 December 2026
- **Discoverer:** Arnav Garg ([arnavgarg.in](https://arnavgarg.in))
- **Proof:** all twenty terms are proven prime. Each has an ECPP certificate in the format of [CM](https://www.multiprecision.org/cm/) by
  Andreas Enge, checked with its `ecpp-check` verifier.
- The terms for n = −1 and n = 20 are composite, so the progression has exactly twenty terms.

On 1 December 2026, the largest AP-20 on Norman Luhn's
[list of records for primes in arithmetic progression](https://www.pzktupel.de/PAP/aprecords.php) (page updated 29 November 2026) was
a 30-digit AP-20 (Norman Luhn, 14 August 2025).

## The terms

| n | term |
|---|---|
| 0 | 1305747767051506750500612274517 |
| 1 | 1319715859582278444255250752797 |
| 2 | 1333683952113050138009889231077 |
| 3 | 1347652044643821831764527709357 |
| 4 | 1361620137174593525519166187637 |
| 5 | 1375588229705365219273804665917 |
| 6 | 1389556322236136913028443144197 |
| 7 | 1403524414766908606783081622477 |
| 8 | 1417492507297680300537720100757 |
| 9 | 1431460599828451994292358579037 |
| 10 | 1445428692359223688046997057317 |
| 11 | 1459396784889995381801635535597 |
| 12 | 1473364877420767075556274013877 |
| 13 | 1487332969951538769310912492157 |
| 14 | 1501301062482310463065550970437 |
| 15 | 1515269155013082156820189448717 |
| 16 | 1529237247543853850574827926997 |
| 17 | 1543205340074625544329466405277 |
| 18 | 1557173432605397238084104883557 |
| 19 | 1571141525136168931838743361837 |

The same list is in [`terms.txt`](terms.txt).

## Files

| file | what it is |
|---|---|
| `terms.txt` | all twenty terms in decimal |
| `certificates/t<n>.ecpp.cert` | ECPP certificate of term n (CM format) |
| `certificates.zip` | the same 20 certificate files in one archive |
| `record.json` | the numbers above, for scripts |

## Checking it yourself

Probable-prime check of all terms, and that they form the progression (Python with gmpy2):

```python
import gmpy2
a, d, p = 679100631, 7264604, gmpy2.primorial(59)
terms = [(a + d * n) * p + 21347 for n in range(20)]
assert all(gmpy2.is_prime(t) for t in terms)
assert all(len(str(t)) == 31 for t in terms)
assert not gmpy2.is_prime((a - d) * p + 21347) and not gmpy2.is_prime((a + 20 * d) * p + 21347)
print("20 terms, 31 digits each, probable primes")
```

Proofs, with CM installed:

```
for n in $(seq 0 19); do ecpp-check -f certificates/t$n.ecpp.cert; done
```

Each run should print that the file contains a valid ECPP certificate in the CM format. The first number in each
certificate is the term it proves.
