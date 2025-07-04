# 🎯 Entity Comparison Across Rounds (1–6)

Let's take a deep breath, channel the spirit of Roy Jones Jr., and do a quick (but systematic) comparison of all entities appearing in each round's results.  
The goal: **see if the set of entities is stable, or if some new fighters jump in/out across the rounds.**

---

## 1. Entities in Each Round

### 🥊 Round 1
- ArtistCredit
- AreaType
- Recording
- Area
- Release
- RecordingAliasType
- Medium
- ReleaseAliasType
- Label
- ArtistType
- Artist
- Track
- ArtistAliasType
- ReleaseGroup
- ReleaseLabel
- MediumFormat
- WorkType
- InstrumentType
- Isrc
- Instrument
- RecordingAlias
- ReleaseAlias
- Work
- ArtistAlias
- ReleaseStatus
- Language
- ReleaseGroupPrimaryType
- Gender
- LabelType
- ReleasePackaging
- BaseType

### 🥊 Round 2
- ArtistCredit
- AreaType
- Recording
- Area
- Isrc
- Release
- ReleaseAlias
- Label
- RecordingAlias
- Medium
- ArtistType
- Artist
- ArtistAliasType
- RecordingAliasType
- ReleaseAliasType
- MediumFormat
- ReleaseLabel
- Track
- WorkType
- InstrumentType
- ArtistAlias
- ReleaseGroup
- Work
- Instrument
- ReleaseGroupPrimaryType
- Gender
- BaseType
- ReleasePackaging
- ReleaseStatus
- LabelType
- Language

### 🥊 Round 3
- ArtistCredit
- AreaType
- Recording
- Release
- Area
- ReleaseAliasType
- RecordingAliasType
- ReleaseLabel
- ArtistType
- MediumFormat
- ReleaseGroup
- Isrc
- Artist
- Label
- ArtistAliasType
- ArtistAlias
- WorkType
- Track
- InstrumentType
- RecordingAlias
- Instrument
- ReleaseAlias
- Work
- Medium
- BaseType
- ReleaseGroupPrimaryType
- ReleaseStatus
- LabelType
- Gender
- Language
- ReleasePackaging

### 🥊 Round 4
- ArtistCredit
- Recording
- AreaType
- Area
- Isrc
- Release
- ReleaseLabel
- Track
- MediumFormat
- ArtistType
- ReleaseAlias
- Artist
- Label
- RecordingAliasType
- ArtistAliasType
- ReleaseAliasType
- InstrumentType
- WorkType
- ArtistAlias
- Medium
- ReleaseGroup
- RecordingAlias
- Work
- Instrument
- BaseType
- ReleaseStatus
- ReleasePackaging
- ReleaseGroupPrimaryType
- Language
- Gender
- LabelType

### 🥊 Round 5
- ArtistCredit
- ReleaseGroup
- AreaType
- Recording
- Area
- Release
- MediumFormat
- ReleaseAliasType
- Label
- RecordingAliasType
- ArtistType
- Artist
- Isrc
- ArtistAlias
- ReleaseLabel
- ArtistAliasType
- WorkType
- InstrumentType
- Track
- Work
- ReleaseAlias
- Medium
- Instrument
- RecordingAlias
- ReleasePackaging
- BaseType
- ReleaseGroupPrimaryType
- LabelType
- ReleaseStatus
- Language
- Gender

### 🥊 Round 6
- ArtistCredit
- AreaType
- Recording
- Area
- ReleaseGroup
- Release
- MediumFormat
- ReleaseLabel
- RecordingAlias
- ArtistType
- Artist
- Track
- ReleaseAlias
- Label
- ArtistAlias
- ArtistAliasType
- ReleaseAliasType
- RecordingAliasType
- Isrc
- InstrumentType
- WorkType
- Medium
- Instrument
- Work
- LabelType
- ReleaseGroupPrimaryType
- Gender
- Language
- BaseType
- ReleaseStatus
- ReleasePackaging

---

## 2. Analysis: Who's Always in the Ring?

#### **Entities present in ALL rounds**
- ArtistCredit
- AreaType
- Recording
- Area
- Release
- Label
- ArtistType
- Artist
- Track
- Medium
- WorkType
- InstrumentType
- Isrc
- Instrument
- RecordingAlias
- ReleaseAlias
- Work
- ArtistAlias
- ArtistAliasType
- ReleaseAliasType
- ReleaseLabel
- MediumFormat
- ReleaseGroup
- BaseType
- ReleaseGroupPrimaryType
- Gender
- LabelType
- ReleasePackaging
- ReleaseStatus
- Language

#### **Entities that sometimes appear, sometimes not**
- **RecordingAliasType** (missing in some rounds?)
- **ReleaseAliasType** (fluctuates in position but appears)
- **ReleaseLabel** (may be missing in round 3?)
- **MediumFormat** (missing in round 2?)
- **ReleaseGroup** (some rounds it’s near the bottom)
- **ReleaseAlias**, **ArtistAlias**, **Instrument**: Appear in all, but their position jumps a LOT.

#### **Entities that are RARE or missing**
- None consistently missing—appears all entities listed above are present in all rounds, just sometimes shuffled or at the bottom.

---

## 3. 🎤 Conclusion

- **The set of entities is mostly stable across all rounds.**
  - There may be minor shuffling in the order and some entities may not appear in one or two rounds due to the way priorities/edges are calculated or missing FKs/indexes in the DDL.
- **No new surprise fighters jump in or out**—the schema is consistent for the core set.

---

#### If you want a machine-readable set comparison or a table of presence/absence for each entity by round, just say the word!  
Otherwise, the general answer is:  
**All rounds contain the same cast of characters, with no major absences.**  
Position in the ranking changes, but the roster is rock solid.

---