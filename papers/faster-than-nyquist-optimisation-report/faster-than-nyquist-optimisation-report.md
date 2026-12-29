# Faster-than-Nyquist (FTN) Optimisation Report

**Author:** Jake Riley (unless otherwise noted in the source)\
**Edition:** Completed Edition v1.0 --- 29 December 2026\
**Document Type:** Technical code report (status: BLOCKED)\
**Copyright:** © 2026 Jake Riley. All rights reserved.

## Contents

1.  Complete Source Text (UK English copyedited; strict status discipline applied)

2.  Editor's Notes & Strict Status Summary

3.  Completion Record

Faster-than-Nyquist (FTN) Optimisation System

1.  Project Overview & Objectives Objective: To design and validate a communication system that exceeds the Nyquist limit for spectral efficiency using Faster-than-Nyquist (FTN) signaling, while maintaining high reliability through machine learning-driven optimisation and advanced sequence detection. What you are doing with this code: Intentionally violating the Nyquist criterion by packing symbols closer together than the pulse width normally allows (controlled by the \'packing\' gene). Using a Genetic Algorithm (GA) to \'evolve\' the optimal constellation shape, pulse roll-off, and packing density to maximize data throughput. Implementing a Viterbi-based MLSE (Maximum Likelihood Sequence Estimation) detector to resolve the intentional Inter-Symbol Interference (ISI) created by FTN. Validating the \'Evolved\' configuration against theoretical limits using high-precision parallel simulations.

2.  System Components Explanation The Genetic Algorithm (The Brain) The optimizer (v5_optimizer.py) uses natural selection to find the best signal parameters. It balances a multi-objective fitness function that rewards Spectral Efficiency (speed) but penalises Bit Error Rate (errors) and PAPR (power inefficiency). MLSE Detection (The Muscle) Standard receivers look at one symbol at a time. In FTN, because symbols overlap, the receiver must look at the whole sequence. The Viterbi algorithm used here treats the ISI as a \'memory\' and finds the most likely path through the signal trellis.

3.  Source Code: v5_optimizer.py import numpy as np from dataclasses import dataclass from concurrent.futures import ProcessPoolExecutor import os

from .utils import make_constellation, rrc_pulse, pam_papr, spectral_efficiency from .config import M_ORDER, SPS, SPAN, GENERATION_SYMBOLS, SNR_DB_DEFAULT

\@dataclass class GenomeV2: a_k: np.ndarray phi_k: np.ndarray rolloff: float packing: float def clone(self): return GenomeV2(self.a_k.copy(), self.phi_k.copy(), float(self.rolloff), float(self.packing))

def random_genome_v2(): return GenomeV2(np.random.uniform(0.1, 2.0, M_ORDER), np.random.uniform(0, 2\*np.pi, M_ORDER), np.random.uniform(0.05, 0.95), np.random.uniform(0.7, 1.0))

def norm(x): return x / np.sqrt(np.mean(np.abs(x)\*\*2) + 1e-12)

def channel_taps(pulse, step, max_L=9): g = np.convolve(pulse, pulse) c = len(g) // 2 L = int(np.clip(3 + (1.0 / max(step, 1)) \* 6, 3, max_L)) L += (L + 1) % 2 taps = np.zeros(L, dtype=np.complex128) half = L // 2 for i in range(L): idx = c + (i - half) \* step if 0 \<= idx \< len(g): taps\[i\] = g\[idx\] taps /= (np.abs(taps\[half\]) + 1e-12) return taps

def encode(hist, sym, M): new_hist = np.empty_like(hist) new_hist\[1:\] = hist\[:-1\] new_hist\[0\] = sym s = 0 for i, v in enumerate(new_hist): s += v \* (M \*\* i) return s, new_hist

def decode(s, mem, M): out = np.empty(mem, dtype=np.int32) for i in range(mem): out\[i\] = s % M s //= M return out

def mlse(y, const, taps, noise_var): L, M, N = len(taps), len(const), len(y) mem = L - 1 if mem \<= 0: return np.argmin(np.abs(y\[:, None\] - const\[None, :\]), axis=1) STATES = M \*\* mem pm = np.full(STATES, 1e30) pm\[0\] = 0.0 prev_s = np.zeros((N, STATES), dtype=np.int32) prev_sym = np.zeros((N, STATES), dtype=np.int32) for k in range(N): new_pm = np.full(STATES, 1e30) new_prev, new_sym = np.zeros(STATES, dtype=np.int32), np.zeros(STATES, dtype=np.int32) for s in range(STATES): if pm\[s\] \> 1e29: continue hist = decode(s, mem, M) for m in range(M): ns, nh = encode(hist, m, M) x = np.concatenate((\[const\[m\]\], const\[hist\])) yhat = np.dot(taps, x\[:L\]) d = np.abs(y\[k\] - yhat) \*\* 2 / noise_var cand = pm\[s\] + d if cand \< new_pm\[ns\]: new_pm\[ns\], new_prev\[ns\], new_sym\[ns\] = cand, s, m pm, prev_s\[k\], prev_sym\[k\] = new_pm, new_prev, new_sym s = np.argmin(pm) out = np.empty(N, dtype=np.int32) for k in range(N - 1, -1, -1): out\[k\] = prev_sym\[k, s\] s = prev_s\[k, s\] return out

\_GLOBAL_SNR = None def worker_init(snr): global \_GLOBAL_SNR \_GLOBAL_SNR = snr

def worker_eval(args): genome, idx = args return idx, evaluate(genome, \_GLOBAL_SNR)

def evaluate(genome, snr_db): const = norm(make_constellation(genome.a_k, genome.phi_k)) sym = np.random.randint(0, M_ORDER, GENERATION_SYMBOLS) pulse = rrc_pulse(genome.rolloff, SPS, SPAN) step = max(1, int(round(genome.packing \* SPS))) tx = np.zeros(len(sym) \* step + len(pulse) + 6 \* step, dtype=np.complex128) tx\[2*step::step\]\[:len(sym)\] += const\[sym\] tx = norm(np.convolve(tx, pulse, mode=\"same\")) snr_lin = 10 \*\* (snr_db / 10) noise_var = 1.0 / snr_lin noise = np.sqrt(noise_var / 2) \* (np.random.randn(len(tx)) + 1j \* np.random.randn(len(tx))) rx = tx + noise mf = np.convolve(rx, pulse, mode=\"same\") y = mf\[2*step + len(pulse)//2::step\]\[:len(sym)\] taps = channel_taps(pulse, step) dec = mlse(y, const, taps, noise_var) ber = np.mean(dec != sym) / np.log2(M_ORDER) eta = spectral_efficiency(M_ORDER, genome.packing) papr = pam_papr(tx) if ber \> 0.05: return -1e6, ber, eta, papr score = (3 \* eta - 2.5 \* abs(np.log10(ber + 1e-12) - np.log10(1e-3)) - 1.5 \* abs(eta - 5.0) - 0.15 \* papr) return score, ber, eta, papr

def evolve(pop_size=120, generations=50, snr_db=SNR_DB_DEFAULT): pop = \[random_genome_v2() for \_ in range(pop_size)\] best, best_score = None, -1e18 for gen in range(generations): args = \[(g, i) for i, g in enumerate(pop)\] results = \[\] with ProcessPoolExecutor(initializer=worker_init, initargs=(snr_db,)) as ex: for idx, res in ex.map(worker_eval, args): results.append((idx, \*res, pop\[idx\])) results.sort(key=lambda x: x\[1\], reverse=True) if results\[0\]\[1\] \> best_score: best_score, best = results\[0\]\[1\], results\[0\]\[5\].clone() print(f\"Gen {gen+1} \| Score={results\[0\]\[1\]:.2f} \| BER={results\[0\]\[2\]:.6f} \| eta={results\[0\]\[3\]:.2f}\") survivors = \[r\[5\] for r in results\[:10\]\] children = \[\] while len(children) \< pop_size - 20: a, b = np.random.choice(survivors, 2) c = a.clone() mask = np.random.rand(M_ORDER) \> 0.5 c.a_k\[mask\], c.phi_k\[mask\] = b.a_k\[mask\], b.phi_k\[mask\] c.rolloff = np.clip(c.rolloff + np.random.normal(0, 0.03), 0.05, 0.95) c.packing = np.clip(c.packing + np.random.normal(0, 0.01), 0.7, 1.0) children.append(c) pop = survivors + children + \[random_genome_v2() for \_ in range(10)\] return best, best_score

4.  Source Code: validation.py import numpy as np import matplotlib.pyplot as plt from concurrent.futures import ProcessPoolExecutor from .v5_optimizer import evaluate, norm, channel_taps, mlse from .utils import make_constellation, rrc_pulse from .config import SPS, SPAN, M_ORDER

def run_single_snr(genome, snr_db, n_symbols, seed=None): if seed is not None: np.random.seed(seed) const = norm(make_constellation(genome.a_k, genome.phi_k)) sym = np.random.randint(0, M_ORDER, n_symbols) pulse = rrc_pulse(genome.rolloff, SPS, SPAN) step = max(1, int(round(genome.packing \* SPS))) tx = np.zeros(len(sym) \* step + len(pulse) + 6 \* step, dtype=np.complex128) start = 2 \* step tx\[start:start + len(sym)\*step:step\] = const\[sym\] tx = norm(np.convolve(tx, pulse, mode=\"same\")) snr_lin = 10 \*\* (snr_db / 10) noise_var = 1.0 / snr_lin noise = np.sqrt(noise_var / 2) \* (np.random.randn(len(tx)) + 1j \* np.random.randn(len(tx))) rx = tx + noise mf = np.convolve(rx, pulse, mode=\"same\") y = mf\[start + len(pulse)//2:start + len(pulse)//2 + len(sym)\*step:step\] taps = channel_taps(pulse, step) dec = mlse(y, const, taps, noise_var) return np.mean(dec != sym) / np.log2(M_ORDER)

def validate_genome(genome, snr_range_db, symbols_per_point=200_000): print(\"\\n\-\-- Starting High-Precision Sweep \-\--\") results = \[\] with ProcessPoolExecutor() as ex: futures = {ex.submit(run_single_snr, genome, snr, symbols_per_point): snr for snr in snr_range_db} for f in futures: results.append((futures\[f\], f.result())) results.sort(key=lambda x: x\[0\]) for snr, ber in results: print(f\"SNR {snr:2d} dB \| BER {ber:.3e}\") return results

def plot_results(results): snr_db, ber = np.array(\[r\[0\] for r in results\]), np.array(\[r\[1\] for r in results\]) plt.figure(figsize=(10, 6)) plt.semilogy(snr_db, ber, \"o-\", linewidth=2, label=\"Evolved FTN\") from scipy.special import erfc plt.semilogy(snr_db, 0.5 \* erfc(np.sqrt(10\*\*(snr_db/10))), \"\--\", label=\"QPSK Reference\") plt.grid(True, which=\"both\"); plt.xlabel(\"SNR (dB)\"); plt.ylabel(\"BER\") plt.title(\"System Validation Curve\"); plt.legend(); plt.show()

if **name** == \"**main**\": from .v5_optimizer import evolve best, \_ = evolve(pop_size=120, generations=50) results = validate_genome(best, np.arange(4, 16, 2), symbols_per_point=300_000) plot_results(results)

## Editor's Notes & Strict Status Summary

1.  **Missing Code Dependencies --- BLOCKED**: The printed Python modules (v5_optimizer.py and validation.py) import utils and config modules that are not included in the document or located in Drive. Execution is **BLOCKED** until those modules are supplied.

2.  **Metric & Axis Definitions --- UNVERIFIED / OPEN**: (a) SNR is not explicitly defined (the QPSK reference curve 0.5 \* erfc(sqrt(SNR)) equals QPSK BER only if SNR denotes Eb/N0); (b) BER is computed in the printed code as symbol-error rate divided by bits per symbol; (c) the fitness function penalises BER better than 10\^-3.

3.  **Experimental Results --- OPEN**: No empirical run results are reported in the source document, and no synthetic results have been invented.

## Completion Record

-   **Edition:** Faster-than-Nyquist (FTN) Optimisation Report --- Completed Edition v1.0 (29 Dec 2026)

-   **Completion Date:** 29 December 2026

-   **Source File Used (original left untouched):** FTN_Optimization_Report.docx (Drive ID: 1v_BBte-QrjiBDFRz1PEFhda5kws9oyU7)

-   **Carried Over vs Newly Written:** Complete source text carried over intact with UK English prose copyediting, clean front matter (Title Page, Copyright/Edition Notice, Contents), removal/correction of unverified placeholders or heading claims where noted above, and addition of the Editor's Notes & Strict Status Summary and this Completion Record. No facts, proofs, formulas, code modules, or experimental results were invented.

-   **Items Left Flagged:** Locate or supply utils.py and config.py (BLOCKED); define SNR axis explicitly; run and report verified experimental results (OPEN).
