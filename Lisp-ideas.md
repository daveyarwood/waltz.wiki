```
(note-number Eb5)

(note-octave 45)

(spell-note 61 D)

(chord C E G)

(build-chord Cdim11)
(build-chord B3 Cmaj7)
(build-chord G2 [P8 P5 P4 m3])
(octave-span (build-chord G2 [P8 P5 P4 m3]))

(interval+ C#4 m6)
```

```
(with-reference-pitch 430
  (note->hz Bb6))

(with-tuning-system pythagorean D
  (note->hz Bb6))
```

```
(beats (duration 8) (duration 8))
(duration (dots 8 1))
(duration (dotted 8))
(duration (double-dotted 4))
(duration (triple-dotted 2))

(duration->ms (beats 1) 120)
```