# Music Similarity

- [a_large_scale_eval.pdf](https://github.com/user-attachments/files/25274281/a_large_scale_eval.pdf)
- [music_similarity_measures_whatstheuse.pdf](https://github.com/user-attachments/files/25274294/music_similarity_measures_whatstheuse.pdf)
- [probabilistic_logic_programming_problog.pdf](https://github.com/user-attachments/files/25274310/probabilistic_logic_programming_problog.pdf)
- [survery_from_music_context_data.pdf](https://github.com/user-attachments/files/25274318/survery_from_music_context_data.pdf)
- [korzeniowski.pdf]()              
- [schweiger.pdf]()                 
- [Serra_Pro_Musi.pdf]()             


# Citations

Here are the research references underpinning each component:

## Key Compatibility — Krumhansl-Kessler Profiles

Krumhansl, C. L. (1990). Cognitive Foundations of Musical Pitch. Oxford University Press.
The 12-element probe-tone rating profiles (major and minor) are from Chapter 2. Inter-key similarity = Pearson correlation between rotated profiles.

## Tempo Compatibility — Weber's Law

Drake, C. & Botte, M.-C. (1993). "Tempo sensitivity in auditory sequences: Evidence for a multiple-look model." Perception & Psychophysics, 54(3), 277–286.
JND for tempo ≈ 4% of reference BPM. We use Gaussian decay with σ = 3 × JND.
Timbre (MFCC) — Bhattacharyya Distance + Coefficient

Aucouturier, J.-J. & Pachet, F. (2002). "Music Similarity Measures: What's the Use?" Proceedings of ISMIR 2002.
Single-Gaussian MFCC model. Bhattacharyya coefficient BC = exp(-D_B) as the principled distance-to-similarity conversion.
MFCC c₀ exclusion

Berenzweig, A. et al. (2004). "A Large-Scale Evaluation of Acoustic and Subjective Music-Similarity Measures." Computer Music Journal, 28(2), 63–76.
Drop c₀ from MFCC distance to avoid double-counting with loudness.
General MIR context / weight structure

Knees, P. & Schedl, M. (2013). Music Similarity and Retrieval. Springer.
MFCCs as dominant signal for timbral similarity, multi-component weighted scoring.

## Artist Similarity — Graph Neural Networks

Korzeniowski, F., Oramas, S., & Gouyon, F. (2021). "Artist Similarity with Graph Neural Networks."
In *Proceedings of the 22nd International Society for Music Information Retrieval Conference (ISMIR 2021)*, pp. 350–357.
Justifies using the MusicBrainz artist relationship graph as a similarity signal that
outperforms purely content-based features. Underpins `artist_compatibility_prob` in Module 1.

## Era / Temporal Coherence in Playlists

Schweiger, H., Parada-Cabaleiro, E., & Schedl, M. (2025).
"The impact of playlist characteristics on coherence in user-curated music playlists."
*EPJ Data Science*, 14(24). https://doi.org/10.1140/epjds/s13688-025-00531-3
Empirical evidence that temporal proximity (release-year clustering) is a key driver of
listener-perceived playlist coherence. Underpins the era-compatibility Gaussian decay.

## Genre — Editorial Metadata

Alonso-Jiménez, P., Serra, X., & Bogdanov, D. (2022).
"Music Representation Learning Based on Editorial Metadata from Discogs."
In *Proceedings of the 23rd International Society for Music Information Retrieval Conference (ISMIR 2022)*, pp. 825–833.
Shows curated editorial metadata (genre taxonomy) consistently outperforms user-generated tags
for retrieval and similarity. Justifies using MusicBrainz curated genres as a separate dimension
alongside ListenBrainz user tags.
