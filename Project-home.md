1. Project Overview
1.1 Project Title Exploring Voice and Gesture Interaction in 3D Environments

1.2 Project Description
This project explores a multimodal approach to 3D scene manipulation by combining voice commands and hand gestures. Using standard hardware (a laptop webcam and microphone, or potentially a smartphone's motion sensors), the system aims to let users place and modify 3D objects such as furniture in a virtual room or elements in a game level without relying on a traditional mouse and keyboard. Because our specific technical stack and exact interaction scope are still being finalized, the project remains flexible across different 3D environments and input combinations.

1.3 Project Aims and Objectives

Aim: To design, build, and evaluate an intuitive voice-and-gesture interface for basic 3D design tasks.

Objectives:


Develop a simple 3D scene editor supporting core actions: placing, moving, rotating, scaling, and recoloring objects.

Integrate voice recognition and/or webcam-based hand tracking (or smartphone pointer simulation) as alternative input channels.

Conduct a comparative user study assessing how multimodal input (voice + gesture) performs against traditional mouse/keyboard and voice-only controls in terms of speed, accuracy, and user fatigue.

2. Problem Statement
2.1 Existing Interaction Methods
Currently, 3D design and scene arrangement rely heavily on the traditional mouse and keyboard. Alternatively, some systems utilize standalone voice assistants or specialized hardware like muscle-sensing wristbands.

2.2 Challenges and Limitations

Mouse and Keyboard: Originally engineered for 2D flat screens, they force users to translate natural spatial intentions (e.g., "put that there, a bit bigger") into complex sequences of small, repetitive clicks and widget manipulations.

Voice Alone: Standalone voice commands are often slow and lack spatial precision when specifying exact coordinates, rotations, or scales.

Physical Fatigue & Hardware Barriers: Holding arms mid-air for extended gesture control leads to physical tiredness, while specialized wearables like muscle-sensing wristbands are not universally accessible.

2.3 Motivation for Alternative Interaction Methods
By pairing voice with hand gestures, each modality can play to its strengths: voice handles discrete commands and actions, while gestures provide direct spatial pointing and manipulation. Utilizing a standard webcam (or smartphone) eliminates the need for expensive hardware while creating a more direct, natural 3D design workflow.

3. Target Users
3.1 Potential User Groups

Beginners: Casual users looking to arrange simple 3D spaces (such as virtual room planning) without learning complex CAD or 3D modeling shortcuts.

3D Designers: Users who regularly arrange 3D scenes, furniture layouts, or game levels and may benefit from a more fluid, expressive way to block out ideas.

3.2 User Needs and Expectations

Reliability: High recognition accuracy (e.g., targeting at least 90% of commands understood) across varying lighting conditions and user accents.

Control and Error Recovery: Clear visual feedback showing what the system recognized before executing major changes, alongside a reliable undo function.

Comfort and Accessibility: Short, manageable interaction sequences to prevent physical fatigue, plus accessible fallback options for users who cannot speak or gesture precisely.

Privacy: Assurance that camera and microphone feeds are processed purely for live recognition and are never recorded or stored.


4. User Scenario
4.1 Preliminary Use Case

Scenario A (Room Furnishing): A user furnishes a virtual room by spawning furniture items, moving them into position, rotating them to face the right wall, scaling their size, and changing their color.

Scenario B (Collaborative Correction): While arranging the scene with an observer watching and commenting, the user makes an unintended placement, quickly spots what the system registered, and triggers an undo/correction command to fix the mistake.

4.2 Potential Interaction Methods
Depending on our final design direction, interactions may include:

Multimodal (Voice + Gesture): Pointing or pinching via webcam hand tracking to select and position an object while saying commands like "move this", "make it bigger", or "change colour".

Single-Modality Focus (Fallback Scope): Focusing deeply on either voice-driven manipulation or gesture-driven tracking if development time is constrained.

Device-Assisted Pointer (Stretch Option): Using a smartphone's motion sensors to simulate a wearable wristband pointer alongside voice commands.

4.3 Expected User Experience
The interaction should feel direct and natural, adhering to core HCI principles: gestures should naturally map to spatial intentions, on-screen visual feedback should immediately confirm recognized inputs, and mistakes should be effortless to reverse without frustration or heavy physical strain.

5. Research Questions
5.1 Primary Research Question Does combining voice commands with hand gestures make simple 3D design tasks faster, more accurate, or more pleasant than using a mouse and keyboard, or than using voice alone?

5.2 Research Objectives

Measure and compare task completion times across up to three conditions: Mouse & Keyboard, Voice Only, and Voice + Gesture.

Evaluate spatial accuracy, error rates, and frequency of undo actions across the chosen input methods.

Assess subjective user experience, specifically looking at physical tiredness, perceived task load, and overall system usability.

6. Evaluation Plan
6.1 Proposed Evaluation Methods

Within-Subject User Study: Approximately 5 to 10 participants (such as classmates) will test each active condition. Condition order will be counterbalanced/varied across participants to prevent practice effects, starting with a brief practice round.

Questionnaires & Interviews: Post-condition ratings for physical tiredness, standard usability/workload questionnaires (such as the System Usability Scale [SUS] and/or NASA Task Load Index [NASA-TLX]), and a short concluding interview.

Ethical Safeguards: Informed consent will be collected, all logged data will be anonymized, participants may withdraw at any time, and no raw audio or video will be stored.

6.2 Performance Measures
We will select 2–3 primary metrics from the following options once our prototype is finalized:

Quantitative: Task completion time, number of errors, frequency of undo usage (logged automatically by the system), and closeness of the final arrangement to a target scene.

Qualitative / Subjective: Tiredness ratings (1–10 scale after each condition), NASA-TLX cognitive/physical demand scores, and SUS usability scores (0–100). TBC

6.3 Preliminary Success Criteria

Technical Target: Achieving a baseline recognition accuracy benchmark (e.g., ~90% of intended commands understood under normal conditions).

Experiential Target: Competitive task completion accuracy and positive usability/pleasantness feedback for the multimodal condition without inducing high fatigue scores.

7. Prototype Planning
7.1 Initial Prototype Concept
A lightweight 3D room/scene editor operated via a standard laptop with a webcam and microphone. To keep options open, we are considering a web-based implementation (JavaScript with Three.js) or a standalone engine build (Unity or Godot), paired with existing speech recognition libraries and MediaPipe Hands for webcam tracking.

7.2 Potential Features

Core Features:



3D viewport with basic object manipulation (place, move, rotate, scale, recolor).

Undo functionality and visual status feedback showing recognized voice/gesture inputs.

Automated background logging of task time, errors, and undo triggers.

Stretch Features (Optional):



Projected on-screen hints displaying available voice/gesture commands.

Customizable/personalized user gestures.

Smartphone motion-sensor integration to simulate a muscle-sensing wristband pointer.

7.3 Technical Feasibility and Limitations

Environmental Sensitivity: Webcam hand tracking can degrade in poor lighting, and speech recognition accuracy may vary across different accents or noisy rooms.

Scope Management: Integrating real-time 3D rendering, speech parsing, and computer vision simultaneously can be complex; if time becomes tight, the scope can be safely narrowed to focus on a subset of the inputs.

8. Team Organisation
8.1 Team Roles and Responsibilities

Project Manager (Uday and Michaella): Oversees project progress, coordinates team schedules, and ensures any scope or tool adjustments are agreed upon with the tutor.

Research Lead (Egor): Guides background research, refines the research questions, and establishes target requirements such as recognition accuracy and comfort/fatigue benchmarks.

Design Lead (Kerem): Designs the 3D editor interface, visual feedback indicators, and natural gesture and voice interaction mappings.

Implementation Lead (Uday and Michaella): Builds the 3D scene editor prototype (e.g., using Three.js, Unity, or Godot), integrates voice and webcam hand tracking (e.g., MediaPipe), and implements automatic data logging.

Evaluation Lead (Martin): Plans and runs the within-subject user study, manages ethical consent and questionnaires (such as NASA-TLX and SUS), and leads data analysis using Python or spreadsheets.

Documentation Lead (Mohamad): Compiles project reports, maintains shared documentation, and tracks AI assistant usage in alignment with the module framework.

8.2 Collaboration and Task Management
The team will coordinate tasks, milestones, and deliverables following the "HCI Group Project - Structure and Framework" guidelines. Regular check-ins and shared version control will be used to keep research, design, implementation, and evaluation aligned as the final technical approach is chosen.


9. Project Timeline
9.1 Initial Planning

Review project brief, establish team roles, and explore candidate tools (testing Three.js vs. Unity/Godot, speech APIs, and MediaPipe).

Finalize the technical approach and confirm any scope adjustments with the tutor.

9.2 Research and Requirements

Define exact command vocabularies, gesture mappings, and recognition accuracy targets.

Finalize the evaluation protocol, target 3D scenes, consent forms, and ethics checklist.

9.3 Design, Development and Evaluation

Development: Build the 3D scene editor, integrate input modalities, and implement automated logging and visual feedback.

Testing & Evaluation: Run pilot tests, conduct the counterbalanced within-subject study with 5–10 participants, and administer questionnaires/interviews.

Analysis & Reporting: Analyze collected metrics (averages, ranges, charts), discuss findings, and compile the final project deliverables.



