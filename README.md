# Retina Memory

AI-powered assistive app for blind and visually impaired users. Passively scans the environment, remembers object locations, and helps users find items through voice queries and haptic guidance.

## Quick Start

### Backend
```bash
cd retina-memory/backend
pip install -r requirements.txt
cp .env.example .env
# Edit .env and set GEMINI_API_KEY if using real Gemini API
uvicorn main:app --reload
```

### Frontend
```bash
cd retina-memory/frontend
npm install
npm run dev
```

### Demo Mode
Open http://localhost:5173?demo=true to run without a real camera or API key.

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| VISION_PROVIDER | dummy | `gemini` or `dummy` |
| GEMINI_API_KEY | (empty) | Required when VISION_PROVIDER=gemini |
| MAX_ENTRIES | 100 | Circular buffer size |



RETINA – THE THIRD EYE

Complete Project Master Documentation and Context

Project Title: Retina – The Third Eye
Project Subtitle: AI-Powered Intelligent Vision Assistant for the Visually Impaired
Project Category: Artificial Intelligence, Machine Learning, Computer Vision, Assistive Technology
Primary Objective: To help visually impaired individuals understand their surroundings through AI-powered visual perception, contextual intelligence and voice-based assistance.

---

1. PROJECT INTRODUCTION

Retina – The Third Eye is an AI-powered intelligent vision assistant designed to help visually impaired and blind individuals understand their surroundings and become more independent in their daily lives.

The project aims to develop an intelligent system that uses a camera to capture visual information, processes it using Artificial Intelligence and Computer Vision, understands the surrounding environment, and communicates meaningful information to the user through voice-based assistance.

The central idea behind Retina is to provide visually impaired individuals with an additional digital sense that helps them understand the world around them.

Unlike a conventional object detection application that only identifies individual objects, Retina aims to integrate multiple intelligent capabilities, including:

- Real-time visual assistance using live camera frames.
- AI-powered object detection.
- Scene understanding and contextual descriptions.
- Optical Character Recognition (OCR).
- Obstacle awareness and audio alerts.
- Voice-based assistance.
- Object Memory Engine.
- QR-based mobile connectivity.
- Future integration with AI-powered smart glasses.
- Future support for Indian regional languages.

The project combines Computer Vision, Natural Language Processing, Large Language Models, OCR and voice technologies into a unified assistive technology platform.

The ultimate objective is not to restore physical eyesight but to provide an alternative intelligent way for visually impaired individuals to receive and understand visual information.

2. PROBLEM STATEMENT

Visually impaired individuals face several challenges in their everyday lives because they cannot independently access all the visual information available in their surroundings.

Some major challenges include:

1. Object Identification: Difficulty identifying everyday objects such as chairs, tables, vehicles, people, doors and other objects.
2. Environmental Understanding: Difficulty understanding what is happening in a room, building, street, shop or public environment.
3. Text Recognition: Difficulty reading signboards, product labels, documents, menus, notices and other printed information.
4. Obstacle Awareness: Difficulty identifying objects and obstructions in their walking path.
5. Contextual Understanding: Difficulty understanding the relationships between objects and the overall situation in an environment.
6. Independent Navigation: Dependence on other people for environmental information and assistance.
7. Memory and Object Location: Difficulty remembering where certain objects were previously encountered or placed.

Traditional assistive technologies such as white canes and screen readers provide important assistance, but they do not independently explain every visual detail in the environment.

For example, a white cane can help detect certain physical obstacles, but it cannot explain that a person is sitting near a table, that a signboard contains the words 'Main Entrance', or that a room contains a particular arrangement of objects.

Therefore, there is a need for an intelligent assistive system that can interpret visual information and communicate it through accessible audio interaction.

3. PROPOSED SOLUTION

Retina proposes an AI-powered visual assistance system that combines camera input, computer vision, intelligent interpretation, contextual memory and voice-based communication.

The system captures visual information through a camera and processes the captured frames using AI technologies.

The processed information is used to identify objects, extract text, understand scenes and generate relevant assistance.

The results are communicated to the user through spoken responses and audio alerts.

The general workflow is:

Camera Input → Image Processing → Object Detection and OCR → Scene Understanding → Contextual Assistance → Voice Output.

Retina aims to transform visual information into meaningful audio information so that visually impaired individuals can better understand their surroundings.

4. PROJECT OBJECTIVES

The primary objectives of Retina are:

1. Develop an AI-powered visual assistance platform for visually impaired people.
2. Identify objects in the surrounding environment using computer vision.
3. Provide contextual descriptions of scenes instead of only identifying individual objects.
4. Extract printed text from images using OCR.
5. Generate audio alerts for relevant obstacles.
6. Provide voice-based interaction and assistance.
7. Develop an Object Memory Engine that can retain useful contextual information.
8. Support mobile connectivity through QR-based interaction.
9. Build an accessible and user-friendly interface.
10. Explore integration with wearable devices such as smart glasses.
11. Expand accessibility through Indian regional-language support.
12. Develop an affordable and scalable assistive technology ecosystem.

5. COMPLETE WORKING PRINCIPLE

The Retina system can be explained through the following stages.

Stage 1: Camera Input and Visual Capture

The system receives visual information through a camera.

The camera captures live image frames containing the user's surroundings.

For example, a frame may contain:

- People.
- Chairs.
- Tables.
- Doors.
- Bottles.
- Vehicles.
- Signboards.
- Other environmental objects.

The prototype works with live frames and does not continuously store video recordings.

Stage 2: Image Processing

The captured image frames are passed to the processing pipeline.

The system prepares the visual information for AI-based analysis.

Image processing is important because computer vision models require appropriately prepared image inputs.

Stage 3: Object Detection Using YOLO

YOLO stands for You Only Look Once.

It is an object detection approach used to identify multiple objects within an image.

YOLO analyzes the captured image and produces detection information, including:

- Object class.
- Detection confidence.
- Bounding-box coordinates.
- Object location within the image.

For example, if the camera captures a room, YOLO may identify:

- Person.
- Chair.
- Table.
- Laptop.
- Bottle.

The detected information can then be used by other components of Retina.

YOLO is useful because it supports efficient object detection and is suitable for real-time computer vision applications.

YOLO identifies individual objects, but object identification alone does not provide a complete understanding of the environment.

Therefore, Retina combines object detection with other intelligent components.

Stage 4: Scene Understanding Using Large Language Models

Scene understanding aims to explain the overall environment rather than simply list detected objects.

For example, an object detector may identify:

- Person.
- Chair.
- Table.
- Laptop.

An intelligent scene description could be:

"You are looking at an office environment. A person is sitting near a table, and a laptop is placed on the table."

This makes the information more meaningful for visually impaired users.

Retina uses LLM-based intelligence to support natural-language interpretation and contextual descriptions.

A Large Language Model is an AI model trained to understand and generate human language.

Its role differs from YOLO:

YOLO:

- Identifies objects.
- Determines object locations.
- Provides detection information.

LLM:

- Helps interpret available information.
- Generates natural-language descriptions.
- Helps communicate contextual information.

Stage 5: Optical Character Recognition (OCR)

OCR stands for Optical Character Recognition.

It is a technology that converts text present in an image into machine-readable text.

For example, a visually impaired user points the camera towards a signboard.

The OCR workflow is:

1. Camera captures the signboard.
2. OCR processes the image.
3. Text is extracted.
4. The extracted text is made available for further processing.
5. The system communicates the information through voice.

Example:

Captured text: EXIT.

Spoken response: "There is an exit sign."

OCR can be useful for:

- Signboards.
- Product labels.
- Printed documents.
- Menus.
- Notices.
- Public information boards.
- Other text-containing objects.

Stage 6: Obstacle Awareness

Obstacle awareness helps users become more aware of objects that may affect their movement.

The system uses visual detection information to identify relevant obstacles and generate audio alerts.

Example situations:

- A chair is in the walking path.
- An object is positioned nearby.
- There is an obstruction ahead.

Example audio alert:

"Warning! There is an obstacle ahead."

The purpose is to provide additional environmental awareness.

Retina is intended to complement established mobility aids such as white canes and should not replace them.

Stage 7: Object Memory Engine

The Object Memory Engine is an important component of Retina's broader architecture.

Traditional object detection focuses on identifying objects in the current camera frame.

The Object Memory Engine introduces the concept of retaining useful contextual information from previous interactions.

For example:

First interaction:

- The user encounters an object.
- The system identifies relevant information.
- Useful location-related context can be associated with that interaction.

Later interaction:

- The stored information may help the system retrieve contextual details from a previous interaction.

The broader objective is to move beyond a system that only reacts to the current image.

The memory concept aims to support:

- Retaining useful contextual information.
- Associating information with locations.
- Retrieving previously stored information.
- Supporting continuity between interactions.
- Providing more context-aware assistance.

The current implementation includes optional memory that stores location-related text.

It should not be described as a fully developed human-like memory system or as perfect object tracking.

Stage 8: Voice-Based Output

Voice-based output is one of the most important accessibility features.

The system converts useful information into spoken responses so that the user does not need to depend on reading a screen.

Example outputs:

- "A person is standing in front of you."
- "There is a chair on your left."
- "The signboard says Main Entrance."
- "You are in an office environment."
- "Warning! There is an obstacle ahead."

Voice communication makes the system more accessible and convenient for visually impaired users.

6. COMPLETE SYSTEM WORKFLOW

The conceptual system workflow is:

1. Camera captures live visual information.
2. The captured frame is passed for image processing.
3. YOLO performs object detection.
4. OCR extracts text when required.
5. AI-based scene understanding interprets relevant information.
6. Obstacle awareness processes relevant detection information.
7. The Object Memory Engine supports contextual information retention.
8. The system generates meaningful responses.
9. Voice-based output communicates the results.

Conceptual architecture:

CAMERA INPUT
|
v
IMAGE PROCESSING
|
v
COMPUTER VISION
|
+------------------+
|                  |
v                  v
YOLO DETECTION       OCR
|                  |
+------------------+
|
v
AI SCENE UNDERSTANDING
|
v
CONTEXTUAL ASSISTANCE
|
+-------+-------+
|               |
v               v
OBSTACLE AWARENESS  OBJECT MEMORY
|               |
+-------+-------+
|
v
VOICE GENERATION
|
v
AUDIO OUTPUT TO USER

This is the conceptual architecture. The exact execution order and data flow must be verified against the current source code.

7. TECHNOLOGY STACK

The project combines several technologies.

Programming Language

Python:

- Main backend programming language.
- Used for AI integration.
- Used for computer vision processing.
- Used for image processing.
- Used for integrating different components.

Computer Vision

YOLO:

- Object detection.
- Multiple-object identification.
- Bounding-box generation.
- Object location information.
- Visual environment analysis.

Backend Framework

FastAPI:

- Backend application development.
- API creation.
- Frontend-backend communication.
- Integration of AI processing components.
- Request and response handling.

Frontend Framework

React:

- User interface development.
- Application interaction.
- Frontend component organization.
- Communication with backend APIs.
- Presentation of system information.

Optical Character Recognition

OCR:

- Text extraction from images.
- Signboard recognition.
- Printed information recognition.
- Conversion of visual text into machine-readable information.

Large Language Models

LLMs:

- Natural-language interpretation.
- Contextual descriptions.
- Scene explanation.
- Intelligent response generation.

Additional Technologies and Concepts

Computer Vision:
Allows machines to interpret images and visual information.

Natural Language Processing:
Helps machines understand and process human language.

Text-to-Speech:
Converts text into spoken audio.

Voice Interaction:
Supports accessible communication.

QR Connectivity:
Supports mobile connectivity and access.

Object Memory:
Retains useful contextual information across interactions.

Note: Exact model versions, OCR engines, LLM providers, speech engines, API configurations and deployment tools must be documented from the actual source code rather than assumed.

8. SYSTEM ARCHITECTURE

The Retina architecture can be understood through three major layers.

A. Frontend Layer

Technology: React.

Responsibilities:

- User interface.
- User interaction.
- Access to vision functionality.
- Presentation of system responses.
- Communication with backend APIs.
- Accessibility-oriented interaction.

B. Backend Layer

Technologies: Python and FastAPI.

Responsibilities:

- Receiving frontend requests.
- Managing API communication.
- Handling image-related processing.
- Integrating AI components.
- Coordinating system functionality.
- Managing memory-related operations.
- Returning results to the frontend.

C. AI Processing Layer

Responsibilities:

- YOLO object detection.
- OCR-based text extraction.
- LLM-assisted scene understanding.
- Obstacle awareness.
- Voice-related processing.
- Object Memory Engine operations.

All three layers work together to provide the final assistive experience.

9. OBJECT MEMORY ENGINE – DETAILED CONCEPT

The Object Memory Engine is one of the important differentiating ideas in Retina.

Its objective is to introduce contextual continuity into an AI-powered vision assistant.

A normal object detector identifies objects in the current frame.

A memory-enabled assistant aims to retain useful information from earlier interactions.

Example:

A user encounters an object in a particular location.

The system identifies the object and associates useful information with the location.

Later, previously stored contextual information may help the user retrieve details about that interaction.

The current implementation has optional location-text memory.

The future vision includes:

- Better contextual memory.
- Improved information retrieval.
- More useful location associations.
- Improved continuity.
- More intelligent interaction across multiple sessions.

The Object Memory Engine should be explained as an evolving memory component rather than a fully autonomous memory system.

10. PRIVACY AND DATA HANDLING

Privacy is particularly important because Retina is designed for visually impaired individuals.

The system may capture visual information from private environments such as homes, workplaces and public spaces.

The prototype follows an important privacy-conscious design principle:

- It processes live image frames.
- It does not continuously store video recordings.
- Optional memory stores location-related text.

This reduces unnecessary storage of visual information.

Additional privacy requirements for future development include:

- Secure API communication.
- User consent.
- Access control.
- Secure memory storage.
- Data retention policies.
- Protection of personal information.
- Transparency regarding third-party AI services.

11. FRONTEND AND BACKEND COMMUNICATION

The frontend and backend communicate through APIs.

The general interaction is:

1. The user interacts with the frontend.
2. The frontend sends an appropriate request to the backend.
3. FastAPI receives the request.
4. The backend processes the required functionality.
5. AI components perform the necessary operations.
6. The backend prepares the response.
7. The frontend receives and presents the result.

The exact API endpoints, request schemas, response formats, authentication mechanisms and processing functions must be documented after inspecting the actual repository.

12. QR-BASED MOBILE CONNECTIVITY

QR-based mobile connectivity is part of the broader Retina project.

The idea is to make it easier to connect or access the system through mobile devices.

QR connectivity can help support a more accessible interaction experience and provide a connection between the application and mobile usage.

The precise QR generation, scanning, pairing and communication workflow should be documented using the actual implementation.

13. CURRENT IMPLEMENTATION STATUS

Retina has been developed as a functional prototype.

The project should be represented accurately, distinguishing between implemented functionality and future development.

Known project status from the development discussions:

- Functional AI vision prototype.
- Live-frame processing.
- YOLO/computer vision as a core technology.
- OCR functionality.
- LLM-assisted scene descriptions.
- Obstacle awareness and alerts.
- Voice-based assistance.
- Object Memory Engine component.
- Optional location-text memory.
- QR-based mobile connectivity as part of the broader project.

Future development directions:

- Advanced AI smart glasses.
- Expanded Indian-language support.
- More advanced navigation.
- Improved memory capabilities.
- Greater edge AI processing.
- Commercial deployment.

The system has not been established as a commercially deployed product.

14. PROJECT DEVELOPMENT JOURNEY

Retina has also been part of an innovation and incubation journey.

REVA Nest

The project received pre-incubation support through REVA Nest.

This helped position the project beyond a conventional academic assignment and encouraged exploration of its product potential.

thingQbator – Cohort 9

Retina was associated with the thingQbator Cohort-9 ideation journey.

This provided an innovation-oriented context for exploring the problem, proposed solution and future possibilities.

NASSCOM Future Forge 2026

Retina was associated with NASSCOM Future Forge 2026.

Event details:

- Event: NASSCOM Future Forge 2026.
- Venue: Taj Yeshwantpur, Bengaluru.
- Dates: 6–7 August 2026.

This was an important milestone in the project's innovation journey.

15. GITHUB REPOSITORY AND DEVELOPMENT INFORMATION

GitHub Owner: Yash5683.

Repository: retina-third-eye.

GitHub URL:
https://github.com/Yash5683/retina-third-eye

The project was developed through a GitHub repository containing the main project and related components.

Known development details:

- Main project README.
- Backend.
- Frontend.
- Retina Memory backend.
- Retina Memory frontend.
- Development configuration.

The Retina project was also integrated with Retina Memory development rather than replacing the original project.

Previously used local project directory:

Third Eye/ret
