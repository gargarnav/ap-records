# AP-13: thirteen primes in arithmetic progression, 154 digits

```
(3855412958817 + 3697503326·n)·349# + 1,   n = 0, 1, ..., 12
```

Thirteen primes in arithmetic progression, each with 154 digits. Here 349# is the product of all primes up to 349
(the primorial). The common difference is 3697503326·349#.

- **Found:** 9 December 2026
- **Discoverer:** Arnav Garg ([arnavgarg.in](https://arnavgarg.in))
- **Proof:** all thirteen terms are proven prime. Each has an ECPP certificate in the format of [CM](https://www.multiprecision.org/cm/) by
  Andreas Enge, checked with its `ecpp-check` verifier, and an N−1 certificate.
- The terms for n = −1 and n = 13 are composite, so the progression has exactly thirteen terms.

On 6 December 2026, the largest AP-13 on Norman Luhn's
[list of records for primes in arithmetic progression](https://www.pzktupel.de/PAP/aprecords.php) (page updated 6 December 2026) was
a 152-digit AP-13 (Norman Luhn, 5 January 2026).

## Acknowledgements

Special thanks to **[Dr. Anirudh Singh Rana](https://www.bits-pilani.ac.in/pilani/anirudh-singh-rana/)** (Department of Mathematics, Birla Institute of Technology and Science, Pilani Campus, Pilani, Rajasthan, India, 333031), who made this possible by arranging computing time on **Sharanga**, the high-performance computing facility of the Birla Institute of Technology and Science, Pilani, Hyderabad Campus ([sharanga.hpc.bits-hyderabad.ac.in](https://sharanga.hpc.bits-hyderabad.ac.in/)). The search ran on CPU compute nodes there (a 192-core Zen 4 node, job 489014 and earlier pieces of the same row), and the thirteen proofs on the same node.

I gratefully acknowledge the computing time provided on the high performance computing facility, Sharanga, at the Birla Institute of Technology and Science - Pilani, Hyderabad Campus.

## The terms

| n | term |
|---|---|
| 0 | 1008370558268789597330503830871373526154703875325466798881907694993145400412047746700801532333156920105812552291134831332454132869023345756923549525372291 |
| 1 | 1009337628082805932931581714795895526457845174079667479694991809382111052482525694856392219526554622229519850249788462419551335484657456826987241537182911 |
| 2 | 1010304697896822268532659598720417526760986472833868160508075923771076704553003643011982906719952324353227148208442093506648538100291567897050933548993531 |
| 3 | 1011271767710838604133737482644939527064127771588068841321160038160042356623481591167573593913350026476934446167095724593745740715925678967114625560804151 |
| 4 | 1012238837524854939734815366569461527367269070342269522134244152549008008693959539323164281106747728600641744125749355680842943331559790037178317572614771 |
| 5 | 1013205907338871275335893250493983527670410369096470202947328266937973660764437487478754968300145430724349042084402986767940145947193901107242009584425391 |
| 6 | 1014172977152887610936971134418505527973551667850670883760412381326939312834915435634345655493543132848056340043056617855037348562828012177305701596236011 |
| 7 | 1015140046966903946538049018343027528276692966604871564573496495715904964905393383789936342686940834971763638001710248942134551178462123247369393608046631 |
| 8 | 1016107116780920282139126902267549528579834265359072245386580610104870616975871331945527029880338537095470935960363880029231753794096234317433085619857251 |
| 9 | 1017074186594936617740204786192071528882975564113272926199664724493836269046349280101117717073736239219178233919017511116328956409730345387496777631667871 |
| 10 | 1018041256408952953341282670116593529186116862867473607012748838882801921116827228256708404267133941342885531877671142203426159025364456457560469643478491 |
| 11 | 1019008326222969288942360554041115529489258161621674287825832953271767573187305176412299091460531643466592829836324773290523361640998567527624161655289111 |
| 12 | 1019975396036985624543438437965637529792399460375874968638917067660733225257783124567889778653929345590300127794978404377620564256632678597687853667099731 |

The same list is in [`terms.txt`](terms.txt).

## Files

| file | what it is |
|---|---|
| `terms.txt` | all thirteen terms in decimal |
| `certificates/t<n>.ecpp.cert` | ECPP certificate of term n (CM format) |
| `certificates/t<n>.nminus1.txt` | N−1 certificate of term n: N, the factored part of N−1 and the witnesses |
| `certificates.zip` | the same 26 certificate files in one archive |
| `record.json` | the numbers above, for scripts |

## Checking it yourself

Probable-prime check of all terms, and that they form the progression (Python with gmpy2):

```python
import gmpy2
a, d, p = 3855412958817, 3697503326, gmpy2.primorial(349)
terms = [(a + d * n) * p + 1 for n in range(13)]
assert all(gmpy2.is_prime(t) for t in terms)
assert all(len(str(t)) == 154 for t in terms)
assert not gmpy2.is_prime((a - d) * p + 1) and not gmpy2.is_prime((a + 13 * d) * p + 1)
print("13 terms, 154 digits each, probable primes")
```

Proofs, with CM installed:

```
for n in $(seq 0 12); do ecpp-check -f certificates/t$n.ecpp.cert; done
```

Each run should print that the file contains a valid ECPP certificate in the CM format. The first number in each
certificate is the term it proves.
