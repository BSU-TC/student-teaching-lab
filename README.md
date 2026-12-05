# Student Teaching Lab

A 3D virtual student teaching journey for Ball State University preservice teachers. Players walk Frog Baby through the gate of Cardinal Creek Elementary, a fictional school, and fill a Teacher Gauge by making decisions in eleven practicum scenes.

## Play

Open `index.html` in a browser, or turn on GitHub Pages (Settings > Pages > Deploy from branch > `main` / root). The game then runs at `https://hyeonhoyu.github.io/student-teaching-lab/`.

Controls: arrow keys or WASD to walk, Space or Enter to talk, 1 to 3 to choose. Phones and tablets get an on-screen pad and a Talk button.

## Scenes

1. Main Office check-in
2. Meet the principal
3. Meet your mentor teacher
4. Talk with three students (Maya, Leo, Jordan)
5. Recess duty on the playground
6. Teach a frog life cycle mini lesson
7. Mentor debrief
8. Third grade team PLC meeting
9. IEP meeting
10. Family conference
11. Final evaluation

## Teacher Gauge (InTASC aligned)

| Area | InTASC |
| --- | --- |
| Professionalism | 9: Professional Learning & Ethical Practice |
| Learners | 1-2: Learner Development & Learning Differences |
| Instruction | 6-8: Assessment, Planning & Instructional Strategies |
| Environment | 3: Learning Environments |
| Collaboration | 10: Leadership & Collaboration |

At the end, players download a letter-size PDF certificate with signature lines for the candidate and the instructor. The certificate is a practice simulation record, not an official credential.

## Recording Studio (voices)

`studio/index.html` is a recording studio for the game's voices. Open it at `https://hyeonhoyu.github.io/student-teaching-lab/studio/`, paste a Gemini API key from Google AI Studio, pick a voice and style for each character, and record the script. It rotates through several Gemini TTS models and switches automatically when one reaches its rate or daily limit. Recordings are kept in the browser until you download them as a ZIP.

Upload the `audio` folder from the ZIP (clips plus `manifest.json`) to the root of this repository. The game reads `audio/manifest.json` and plays each recorded line; lines without a clip stay silent.

## Files

- `index.html`: the whole game (Three.js r128 and jsPDF 2.5.1 load from cdnjs)
- `assets/`: Frog Baby artwork, favicon and app icons
- `studio/index.html`: Gemini TTS recording studio for the game's voices
- `audio/` (after recording): voice clips and `manifest.json`

Created by Hyeonho Henry Yu, Ph.D., Teachers College, Ball State University.
