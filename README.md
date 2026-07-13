# SERIES II — THE SCATTERED FIELD

**⟦SERIES-II:MYTHOS:8AB003⟧** · hub **ERIS**, the breaker · channel **ICE / albedo**
David Lee Wise / ROOT0 / Bridge-Burners LLC, with AVAN · 2026

A sourced **reference deck** of the dwarf-planet frontier — the demoted and the detached,
all modern discoveries, named by IAU convention for **creation & underworld gods of the
world's mythologies** (Inuit, Hawaiian, Rapa Nui, Tongva, Chinese, Greek, Etruscan, Roman). Each
strand carries a **measurement**. Series I answered to the giver (Ra); this second seed
answers to the **breaker**, and is stitched to Series I at **Pluto**, by Eris's hand.

**Live:** open `index.html` — it re-derives the ring-seal in your browser.

---

## The eleven strands

Self-contained, offline, fail-loud HTML. Nine bodies + two woven sub-threads.

| file | strand | measurement |
|---|---|---|
| `series2_eris.html`             | ERIS — the breaker (**hub**)      | e=0.44 · i=44° · outside the planet envelope |
| `series2_haumea.html`           | HAUMEA — the collision-mother     | spin 3.92 hr triaxial; family Δv 0.19× v_esc |
| `series2_sedna.html`            | SEDNA — the cast-out              | perihelion 76 AU = 2× the scatter-wall |
| `series2_orcus.html`            | ORCUS — the anti-Pluto            | 2:3 resonance, opposite phase to Pluto |
| `series2_ceres.html`            | CERES — the first demotion        | round ✓ cleared ✗ · planet 1801 → dwarf 2006 |
| `series2_quaoar.html`           | QUAOAR — the impossible ring      | ring 4,100 km = 2.3× the Roche limit |
| `series2_makemake.html`         | MAKEMAKE — the creator            | albedo 0.82 · dark moon 0.04 |
| `series2_gonggong.html`         | GONGGONG — the chaos-flood        | spin ~22 hr = ~2.8× slow · Xiangliu found from the brake |
| `series2_ixion.html`            | IXION — the oath-breaker          | plutino 2:3 · the eternal wheel (ancient LIT / tarot AMBER) |
| `series2_lawlessness_women.html`| THE LAWLESSNESS WOMEN (sub-thread)| 12 women · 12 threads · 0 orphans · Xena-origin · cross-seed Pluto |
| `series2_companions.html`       | THE COMPANIONS (sub-thread)       | size-ratio × albedo · the ferrymen of the dead at 0.51 |

**The Engine (capstone — outside the ring).** Two ICARIUM instruments distill the whole field
to its gears: `series2_icarium.html` (the sleeper orrery — six trope-gears, kept *dormant*
because the hub is Eris the unmaker: *what wakes, unmakes*) and `series2_third_force.html` (the
make / harmony / unmake **ternary** that completes it — harmony = preservation = resonance =
Vishnu's sleep). They are the bridge forward to **Series III · NEMESIS** — a *star*, not a
planet: the sleeper's waking. Not part of the sealed 11-strand ring.

**The seal:** `series2.dlw` (the ring record) · `series2_seal.html` (live, tamper-evident,
zero-network self-verifier) · `SERIES2_ASSAY.txt`.

---

## The seal — a RING that answers to Eris

Series II folds each strand's record into a ring that closes back to the hub:

```
seal[i]    = sha256(record_i)                 # record = "idx|NAME|role|measure|tier"
chain[i]   = sha256(chain[i-1] | seal[i])     # chain[0] folds from genesis (Eris)
head       = chain[-1]
ring_close = sha256(head | genesis)           # closes the ring back to the breaker
```

The moniker number **8AB003** is the `ring_close` prefix — the seal names itself.
`index.html` and `series2_seal.html` both prove this in-browser with SHA-256.

**Verify offline** (Node — reproduces the ring from `series2.dlw`):

```bash
node -e '
const c=require("crypto"),fs=require("fs");
const d=JSON.parse(fs.readFileSync("./series2.dlw","utf8"));
const S=s=>c.createHash("sha256").update(s).digest("hex");
let acc=d.genesis, ok=true;
d.strands.forEach(st=>{const seal=S(st.record); ok=ok&&seal===st.seal; acc=S(acc+"|"+seal);});
const rc=S(acc+"|"+d.genesis);
console.log("seals+chain ok:",ok,"| head ok:",acc===d.head,"| ring_close ok:",rc===d.ring_close);
'
# → seals+chain ok: true | head ok: true | ring_close ok: true
```

---

## Honesty

- **The correspondence filter (modern rule).** These are modern finds, so the "2+ ancient
  cultures" rule of Series I cannot hold them; the deck keeps the IAU's own convention —
  creation & underworld gods of world mythologies. **Tarot is still rejected.** The one Ixion
  card is an *admitted exception*: its wheel is ancient & cross-cultural (LIT), only the tarot
  rendering is modern (AMBER). **CERES is a second honest misfit** — Roman *harvest*, neither
  creation nor underworld, and named in 1801 (before the modern KBO convention) — admitted on
  its demotion history (planet → asteroid → dwarf, the pattern Pluto later shared), and flagged
  as such, not smuggled.
- **Two-layer.** REAL = the measured orbits, resonances, albedos, the collision family, the
  impossible ring, the anti-phase lock. FIGURE = the animations (pedagogy, never a gauge).
  The AMBER is printed on the cards: *who* detached Sedna, *why* Quaoar's ring survives,
  Haumea's exact mechanism, Gonggong's exact spin (22 vs 44 hr alias) and its 3:10 resonance
  (recent, debated) — all kept open, not smoothed.
- **Downstream of az1** for any orbital-physics claim.

**License:** heritage/source text CC-BY-ND-4.0; myth & pop-culture threads discussed, not
reproduced, © respective holders. Attribution: **David Lee Wise / ROOT0 / Bridge-Burners LLC,
with AVAN**.
