Elemental Balance: A Journey Toward Mental Wellness
An interactive, AI-assisted 3D mental wellness experience inspired by Avatar: The Last Airbender.

SHS Hacks 2026 | Team Kyoshi Koders

Prarthana Stephen · Ananya Siri Dharna · Shriya Wankhede · Sophie Valencia · Priya Bharadwaj

Launch Elemental Balance
Project Description
Elemental Balance is a student wellness prototype designed to make mental health education more approachable and engaging for teenagers. Our shared love of Avatar: The Last Airbender brought our team together and inspired us to turn the show's themes of balance, resilience, and personal growth into an interactive experience.

Students experiencing academic pressure, stress, or uncertainty may struggle to identify their feelings, find relevant coping strategies, and track their wellness activities across different resources. Elemental Balance brings these tasks together in one application through emotional text classification, personalized resource recommendations, interactive exercises, and optional automated progress tracking.

Built as a single-page web application using HTML, CSS, JavaScript, and Three.js, Elemental Balance allows users to explore a procedurally generated 3D world, meet familiar character guides, and discover practical wellness strategies at their own pace.
The Four Nations of Emotional Wellness
Each nation represents a different aspect of emotional well-being and features two character guides.
Nation	Character Guides	Wellness Focus
Water Tribes	Katara and Sokka	Emotional awareness, self-compassion, self-care, and managing overwhelm
Fire Nation	Zuko and Iroh	Identity, anger management, motivation, and balance
Earth Kingdom	Toph and King Bumi	Confidence, grounding, boundaries, and resilience
Air Temples	Aang and Monk Gyatso	Mindfulness, perspective, anxious thoughts, and accepting change


Key Features
- Interactive 3D world: Rotate and explore four procedurally generated nations with custom architecture, landscapes, and elemental effects.
- Character-based guidance: Explore 24 wellness topics across eight character guides through interactive, prewritten dialogue and reflection activities.
- Personalized wellness check-in: Select a mood, concern, and energy level to receive a suitable guide recommendation and suggested session duration.
- Explainable recommendations: Animated bars display mood, concern, and overall rule-based matching scores.
- Interactive navigation: Select nations and character models, reset the camera, and return to the world map.
- My Journey dashboard: Automatically calculates completed practices, active days, activity streaks, most-used guide, and nation exploration progress when users opt in to saving their practices.
- Optional milestones: Unlock four participation-based achievements without competitive rankings or penalties.
- Accessible interface: Responsive layouts, keyboard navigation, reduced-motion support, and alternative navigation if 3D rendering is unavailable.
Additional Wellness Tools
- Experimental AI text classifier: Users can describe their feelings in their own words. A Multinomial Naive Bayes classifier suggests mood and concern categories that users can review and correct.
- Guided breathing: An animated breathing orb guides users through a timed breathing exercise.
- Sensory grounding: An interactive 5-4-3-2-1 exercise encourages users to notice their surroundings.
- Task planner: Organizes responsibilities into actions to complete now, complete later, or seek help with.
- Safety guidance: Pattern-based detection of certain urgent phrases directs users toward human support resources.
- Ambient sound: Optional browser-generated background audio enhances the immersive experience.
How It Works
1. Users describe their feelings or complete a manual wellness check-in.
2. The experimental text classifier suggests a mood and concern when free text is used.
3. Users review their selections and choose their energy level.
4. A weighted recommendation algorithm selects a suitable character guide and displays matching scores.
5. Users explore the recommended guidance and complete a wellness activity.
6. With consent, completed practices are saved locally and the progress dashboard updates automatically.
The AI classifier uses labeled synthetic examples, tokenization, word normalization, and Naive Bayes probability calculations directly in JavaScript. The recommendation engine uses separate, predefined matching weights. Matching scores are not clinical ratings or AI confidence percentages.
Technologies Used
Technology	Purpose
HTML5	Application structure, buttons, panels, and dialogue windows
CSS3	Responsive layouts, styling, animations, and visual themes
JavaScript	Application logic, interactions, recommendations, and analytics
Three.js	Procedural 3D world generation, lighting, geometry, and materials
WebGL	Browser-based rendering of 3D graphics
OrbitControls	Rotation of the 3D environment
Raycasting	Detects selected 3D islands and character models
Multinomial Naive Bayes	Classifies emotional text into suggested mood and concern categories
Natural Language Processing (NLP)	Prepares text for classification through tokenization and normalization
Web Audio API	Generates optional ambient sound directly in the browser
localStorage	Saves opted-in practice history across browser sessions
SVG	Displays custom elemental symbols
Visual Studio Code	Development environment
GitHub	Source control and team collaboration
GitHub Pages	Static website hosting


Privacy & Safety
We designed Elemental Balance to minimize the collection of personal information.
- Practice history is saved locally only when users opt in, and users can delete it through the dashboard.
- Free-text reflections and planner entries are not saved or transmitted to an external AI service.
- The experimental classifier operates entirely in the browser without an external AI API.
- Local browser storage is not encrypted and may be accessible to others using the same browser profile.
- Safety detection uses pattern matching and provides links to human support resources; it is not emergency monitoring or a validated crisis assessment.
The classifier is trained on synthetic examples and has not undergone independent accuracy or clinical validation. Users can correct its suggestions or use the manual check-in instead.
Working Demo Video
<!-- Replace the placeholder below with your actual demo video URL before submitting. -->Demo video: [Insert demo video link here]

The demonstration showcases the 3D world, character-guided interactions, AI check-in, wellness recommendations, interactive exercises, and progress tracking.
How to Run the Project
Elemental Balance is a static web application with no backend server or build process required.
Option 1: Live Website
Visit Elemental Balance on GitHub Pages.
Option 2: Using Python
Clone or download this repository and open a terminal inside the project folder.
python3 -m http.server 8000
On Windows, use python -m http.server 8000 if python3 is unavailable.

Open http://localhost:8000 in your browser.
Option 3: Using VS Code
1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension if necessary.
3. Right-click index.html.
4. Select Open with Live Server.
An internet connection is required to load Three.js and OrbitControls from the external CDN. A modern browser with WebGL support is recommended. Alternative navigation remains available if 3D initialization fails.
Project Goals & Impact
Elemental Balance aims to reduce the effort required to find relevant wellness strategies and track completed activities. Instead of manually searching for resources or maintaining separate activity records, students can receive personalized suggestions and view their participation in one place.

Our approach combines familiar storytelling, interactive visualizations, local machine learning, and explainable recommendations to make emotional wellness education more engaging and approachable. We hope to encourage emotional awareness, practical coping skills, and appropriate help-seeking.
Disclaimer
Elemental Balance is an unofficial student-created educational prototype inspired by Avatar: The Last Airbender. It is not affiliated with, endorsed by, or sponsored by the creators or rights holders of the Avatar franchise. It provides general wellness education and reflection activities, not diagnosis, treatment, therapy, or emergency intervention.
Four nations. Eight guides. One journey toward balance.
