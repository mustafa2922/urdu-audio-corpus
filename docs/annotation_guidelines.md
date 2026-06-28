# Annotation Guidelines — Urdu Audio Corpus

## Tier Schema

### transcription
Verbatim transcription. Urdu in Nastaliq, English loanwords in Roman script inline.

### disfluency
Only annotated where present. Tags: [FP] filled pause, [REP] repetition, [FS] false start, [TRUNC] truncated word.

### prosody
Simplified ToBI. H% rising boundary (question), L% falling boundary (statement), IPh mid-phrase boundary, H* pitch accent on prominent syllable.

### code-switch
ENG-LOAN: established English loanword used in Urdu context (data, cable, network).
ENG: active code-switch to English mid-utterance.
MIXED: intra-word mixing.

## Urdu-Specific Decisions
- English technical terms (ڈیٹا، کیبل، نیٹورک) marked ENG-LOAN not ENG — borrowed into Urdu, not a switch
- Background music present in OS_BC_001 — retained, documented in manifest
- Broadcast register: disfluency tier sparse by design, not omission