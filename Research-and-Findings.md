# 1. Overview & Core Design Principle**
In 3D spatial editing, speech is best suited for specifying *what* action to take, while pointing or grabbing is best for indicating *where* it should happen. The primary ergonomic risk of mid-air interaction is arm fatigue ("gorilla arm"), so our system is designed around low-effort, chest-height gestures combined with a concise, high-accuracy voice vocabulary.

## 2. Literature Review & Design Implications**

Multimodal Timing & Task Division (Williams & Ortega, 2020):** In augmented reality manipulation tasks, users naturally start gesturing about 81 ms *before* speaking. Speech works best for abstract actions (creating, deleting, recolouring), while gestures excel at direct spatial manipulation (moving, rotating). Users agree least on gestures for abstract commands, so scaling and recolouring remain voice-only in our system. Because gestures precede words, our system stores a 2-second buffer of pointer history to resolve deictic words like "this" or "there".


* **Point-and-Commit & Voice Shortcuts (Microsoft Mixed Reality Guidance, 2026):** For distant objects, pointing with a ray and pinching to select ("point and commit") is standard. Voice works well for shortcuts that skip multiple steps, though continuous scaling by voice is difficult—leading us to use fixed percentage steps (20%, or 5% for "a bit") and multi-syllable command words to prevent misrecognition. Continuous visual feedback (a listening icon and a "Heard:" banner) keeps the user informed.


* **Deictic Pointing (Piumsomboon et al., 2013):** When users can speak while gesturing in AR, the vast majority of movement gestures simplify to basic pointing because speech carries the action meaning. Pointing is therefore our primary gesture.


* **Ergonomics & Arm Fatigue (Hincapié-Ramos et al., 2014; Meta Quest Best Practices, 2026):** Mid-air arm fatigue ("gorilla arm") increases rapidly when hands are held above heart level or extended far forward. To keep average tiredness at or below 4/10, our tracking zone is mapped to the lower two-thirds of the camera frame so users can rest their elbows on the desk with hands at chest height. A 15 cm hand movement spans the entire virtual room, no pose requires holding for more than 2 seconds, trials are capped at 6 minutes, and participants take 2-minute rest breaks between conditions.



**3. Technical Tool Selection**

* **MediaPipe Gesture Recognizer:** Provides 21 hand landmarks per hand and runs directly in the browser via JavaScript. It supplies 4 built-in poses (`Pointing_Up`, `Open_Palm`, `Thumb_Up`, `Thumb_Down`), while our 5th gesture (`Pinch`) is computed directly from the distance between the thumb tip (landmark 4) and index tip (landmark 8).


* **Web Speech API vs. Vosk:** Chrome's Web Speech API provides free, continuous speech-to-text with interim results, though it routes audio to Google's cloud (requiring disclosure on the participant consent form). Vosk offers offline recognition with a customizable vocabulary (~50 MB model) as a privacy-preserving alternative.


* **Recommended Prototype Stack:** Three.js paired with MediaPipe in the browser offers the fastest path to a working prototype.



**4. Multimodal Interaction Specification**

* **Voice Vocabulary (~30 Commands):** Follows a strict `action + [target] + [amount]` grammar across 9 object types (sofa, chair, table, lamp, bed, shelf, plant, rug, TV) and 8 colours. Core actions include Place (`add a [object]`), Select, Move (`move [target] [direction]`), Move to (`put [target] there`), Rotate, Scale, Recolour, Delete, Undo/Redo, Confirm/Cancel, Deselect, and Help (`what can I say`).


* **Five One-Hand Gestures:**
1. **Point (index finger extended):** Moves the floor cursor ray and highlights objects.


2. **Pinch and hold (thumb + index within ~0.05, release above ~0.08):** Grabs and drags the highlighted object across the floor plane.


3. **Pinch and twist (wrist roll while pinching):** Rotates the held object in 15-degree steps.


4. **Open palm (held 300 ms):** Releases/deselects the object or cancels a pending command.


5. **Thumbs up / Thumbs down (held 500 ms):** Confirms a pending deletion or undoes the last action.




* **Voice + Gesture Fusion Rules:** Saying "this", "that", "it", or "here" targets whatever object was highlighted when the user *started* speaking (using the 2-second pointer history). Saying "there" targets the cursor position when the user *finishes* speaking.



**5. System Requirements & Targets**

* **Must-Have Targets:** ≥ 90% voice accuracy in a quiet room across varied accents (R1, R9); ≥ 90% gesture pose accuracy (R4); ≤ 1 voice false trigger per 5 minutes of normal talk (R3); ≤ 1 accidental grab per 2 minutes of free hand movement (R5); ≥ 20 fps hand tracking rate (R6); ≤ 1.5 s voice action delay (R8); single-step undo for all actions (R10); immediate visual feedback (R11); and strict live-only privacy with zero audio/video written to disk (R14).


* **Aim Targets:** ≥ 80% voice accuracy in 55 dB background noise (R2); ≤ 100 ms gesture feedback delay (R7); mean arm tiredness ≤ 4/10 (R12); and mean System Usability Scale (SUS) score ≥ 68 (R13).



**6. References**

* Hincapié-Ramos, J. D., Guo, X., Moghadasian, P., & Irani, P. (2014). Consumed endurance: A metric to quantify arm fatigue of mid-air interactions. *CHI '14*, 1063–1072.


* Meta (2026). *Hands Best Practices*. Meta Horizon developer docs.


* Microsoft (2026). *Direct manipulation with hands, Point and commit with hands, & Voice input – Mixed Reality design*. Microsoft Learn.


* Piumsomboon, T., Clark, A., Billinghurst, M., & Cockburn, A. (2013). User-defined gestures for augmented reality. *CHI '13 Extended Abstracts*, 955–960.


* Williams, A. S., & Ortega, F. R. (2020). Understanding gesture and speech multimodal interactions for manipulation tasks in augmented reality using unconstrained elicitation. *Proceedings of the ACM on Human-Computer Interaction*, 4(ISS).