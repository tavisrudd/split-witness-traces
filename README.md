# Split Cubics and the Zeros of Symmetric Powers

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25436129-blue.svg)](https://doi.org/10.5281/zenodo.25436129) · Originally published 2026-12-20 ([10.5281/zenodo.25436130](https://doi.org/10.5281/zenodo.25436130))

Tavis Rudd · December 2026

[Working note (PDF)](https://tavisrudd.github.io/split-witness-traces/main.pdf) · [Source](main.tex)

We prove that the number of members of a fixed cubic pencil
with three distinct projective roots over each prime field determines the
rightmost extent of the zeros of every odd symmetric power of an
associated elliptic curve. We use the growth of the positive part
of a triangular prime sum. If the zeros of the completed function
lie on the critical line, the normalized sum tends to the central
order minus 7/2. Ramified fibres account for three units of
this shift and prime squares for the remaining half.

## The count

For each prime p other than 2 and 17, count projective pairs [u : v]
for which

$$
u(Y^3+X^2Y)+v(XY^2+2X^3)
$$

has three distinct projective roots over the prime field. Each pair
counts once. The ordered pairs of different roots lead to the curve
whose Jacobian supplies the symmetric powers. The criterion uses
only the count at each prime and does not give a finite rounding rule.

## Building

With Nix flakes enabled, run `make check` to rebuild the PDF in an
empty directory and compare it byte for byte with `main.pdf`.
Run `make update` after editing the source.

## AI assistance

This project was developed with extensive assistance from OpenAI Codex and
Anthropic Claude. Under the author's direction, the systems assisted with
proof exploration, literature research, exact computation, verification,
and manuscript drafting and revision. The author checked the resulting
arguments, computations, code, and cited sources, reviewed and edited all
AI-assisted material, and assumes responsibility for all content.

## Citation

Tavis Rudd, *Split Cubics and the Zeros of Symmetric Powers*, working notes, December 2026.

## License

Creative Commons Attribution 4.0 International. [License text](LICENSE)
