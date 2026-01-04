<p align="center">
  <br />
  <br />
  <img src="./images/home.png" width="90%" />
</p>

<h1 align="center">Banana Paint Extension (BuildingAI Banana Paint)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.0-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-BuildingAI-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Nuxt-3-00DC82.svg?logo=nuxt.js&logoColor=white" alt="Nuxt 3">
  <img src="https://img.shields.io/badge/NestJS-E0234E.svg?logo=nestjs&logoColor=white" alt="NestJS">
</p>

<p align="center">
  <a href="https://www.buildingai.cc/plugin" target="_blank"><strong>Visit App Store Now</strong></a>
</p>

<p align="center">
  <strong>An intelligent image generation and creative style processing extension based on the BuildingAI platform, enabling everyone to easily create professional-grade illustrations and image effects.</strong>
</p>

<p align="center">
  <em>Supports prompt creation, custom styles, multi-image composition (up to 5 reference images), aspect ratio selection, async task generation, model-based points billing, watermark, and various creative features</em>
</p>

<p align="center">
  <img src="./images/1.png" width="22%" />
  <img src="./images/2.png" width="22%" />
  <img src="./images/3.png" width="22%" />
</p>

---

## Table of Contents

- [Interface Preview](#interface-preview)
- [Product Introduction](#product-introduction)
  - [What is AI Banana Paint Extension](#what-is-ai-banana-paint-extension)
  - [Core Value](#core-value)
  - [Use Cases](#use-cases)
- [Features](#features)
- [Technical Architecture](#technical-architecture)
  - [Tech Stack](#tech-stack)
  - [Core Workflow](#core-workflow)
- [User Manual](#user-manual)
  - [User Guide](#user-guide)
  - [Admin Console Configuration](#admin-console-configuration)
- [Points System](#points-system)
- [FAQ](#faq)
- [License](#license)
- [Contact Us](#contact-us)

---

## Interface Preview

### Homepage Style Gallery

Browse official preset style cases such as product packaging, LEGO models, line art coloring, HD restoration, etc. Apply the same parameters with one click for quick creation.

<p align="center">
  <img src="./images/4.png" width="90%" />
</p>

### Custom Style Painting

In the custom style page, enter prompts, upload reference images, flexibly adjust style descriptions, and generate image works that meet your needs.

<p align="center">
  <img src="./images/5.png" width="90%" />
</p>

### Generation Records List

The system automatically saves all generation records, supporting preview, download, and deletion for easy organization and asset reuse.

<p align="center">
  <img src="./images/6.jpg" width="90%" />
</p>

---

## Product Introduction

### What is Banana Paint Extension

BuildingAI Banana Paint is an AI image generation and style transformation extension integrated into the BuildingAI platform.  
Users don't need to master complex image processing or design skills. They can quickly generate high-quality, diverse style image works by simply entering text descriptions or uploading reference images.

### Core Value

| Value Point | Description |
|-------------|-------------|
| Low Barrier to Creation | No professional art background required, generate images by entering prompts |
| Multiple Style Options | Product packaging, LEGO models, action imitation, character design, line art coloring, HD restoration, and more |
| High Productivity | Generate new images in seconds to tens of seconds, greatly improving creation and iteration efficiency |
| Asset Accumulation | Automatically accumulate generation records and prompts for easy reuse, archiving, and sharing |
| Flexible Integration | Frontend and backend fully based on BuildingAI extension standards, seamlessly integrated with other platform capabilities |

### Use Cases

- E-commerce product packaging and promotional image generation
- Poster design and creative visual sketches
- Avatars, character design images, and anime scenes
- Line art coloring, sketch enhancement, and HD restoration
- Brand visual extension, model display renderings

---

## Features

### Core Features

| Feature | Description |
|---------|-------------|
| Text-to-Image | Enter Chinese or English prompts, and AI automatically generates corresponding images |
| Image-to-Image | Upload reference images for style transfer, repainting, or HD restoration based on the original image |
| Multi-Image Composition | Support combining up to 5 reference images for generation, such as product packaging, action imitation, portrait and background combination, etc. |
| Official Style Cases | Built-in various curated style cases, apply prompts and example images with one click |
| Custom Styles | Support fully custom prompts and reference images to build your own painting style |
| Aspect Ratio Selection | Support selecting common ratios (will be appended to the final prompt) |
| Task Mode | Support both “sync generation (wait for result)” and “create task (return record ID immediately, async generation)” |

### Auxiliary Features

| Feature | Description |
|---------|-------------|
| Generation Records Management | Automatically save all generation tasks, support paginated browsing, preview, download, and deletion |
| Prompt Copying | Support one-click copying of prompts from history records for easy re-editing and quick reuse |
| Reference Image Management | Set generated images directly as reference images for the next creation |
| Multi-language Interface | Built-in Chinese, English, and Japanese multilingual copy, adapting to users of different languages |

---

## Technical Architecture

### Tech Stack

- Frontend Framework: Nuxt 3 + Vue 3 + TypeScript
- UI Components: BuildingAI UI Component Library
- State Management & Tools: Pinia + Composition API + Built-in hooks
- Backend Framework: NestJS
- Database: PostgreSQL + TypeORM
- Cache & Tasks: Redis (relies on main site configuration)
- Storage Service: Local file storage / Object storage (according to main site configuration)

### Core Workflow

#### Image Generation Flow Diagram

```mermaid
sequenceDiagram
    participant User as User
    participant Frontend as Frontend
    participant Backend as Backend
    participant ImageAI as Image Generation Engine
    participant Storage as Storage
    
    User->>Frontend: 1. Enter prompt / Upload reference image / Select style
    Frontend->>Backend: 2. Submit generation request
    Backend->>Backend: 3. Validate configuration and points
    Backend->>ImageAI: 4. Call image generation API
    ImageAI-->>Backend: 5. Return task ID or generation result
    Backend->>ImageAI: 6. Poll task status (if needed)
    ImageAI-->>Backend: 7. Return final image URL
    Backend->>Storage: 8. Download and save image file
    Backend->>Backend: 9. Record generation result and points consumption
    Backend-->>Frontend: 10. Return generation record and image URL
    Frontend-->>User: 11. Display generated image and support download
```

#### Detailed Steps

1. User selects a style (official case or custom) on the frontend, enters prompts, and uploads reference images (optional).
2. Frontend performs basic validation on the form (required fields, image format and size, etc.).
3. Backend validates points rules and configuration (whether charging, how many points consumed per time, etc.).
4. Submit generation task to image generation engine API through backend service.
5. For asynchronous tasks, backend polls task status periodically until completion or failure.
6. After generation is complete, backend downloads the image to local or object storage and records the generation result.
7. Frontend polls or actively requests to fetch generation results, displaying images, prompts, and related information.

---

## User Manual

### User Guide

#### Step 1: Enter Banana Paint Page

Click "Banana Paint" in the navigation bar or app list to enter the extension homepage.  
The homepage is usually divided into two main areas: "Style Cases" and "Custom Style".

#### Step 2: Select Style or Use Custom Mode

- Select "Style Cases" to choose directly from multiple official cases, for example:
  - Product packaging images
  - LEGO models
  - Action imitation
  - Line art coloring
  - HD restoration
- Select "Custom Style" to completely write your own prompts and upload reference images.

#### Step 3: Enter Prompts and Upload Reference Images

- In the prompt input box, describe the content, style, lighting, composition, etc. of the image you want to generate.
- Upload one or more reference images (such as portraits, product images, line art, etc.) according to different style requirements.

Prompt Writing Tips:

```
Clear description of subject + style + scene + lighting + composition + details
Example:
"With the original character as the subject, in a Japanese illustration-style city street, backlight at dusk, warm tones, clean and design-oriented composition"
```

#### Step 4: Click Generate

After confirming parameters, click the "Start Generation" button, and the system will automatically:

1. Validate input parameters and image legality.
2. Validate points balance according to configuration (if billing is enabled).
3. Submit generation task to image generation engine.
4. Return generation result after waiting for some time.

#### Step 5: View, Download, and Reuse

After generation is complete, you can:

- Preview the generated image in full size.
- Download the image to local.
- Set the generated image as a reference image with one click for the next creation.
- View history records in the "Generation Records" page, supporting deletion or download.

### Admin Console Configuration

Administrators can perform global configuration and content management for the Banana Paint extension in the console, including but not limited to:

#### 1. Basic Configuration

Path: `Console → Banana Paint → Configuration Management`

| Configuration Item | Description |
|-------------------|-------------|
| Secret Binding | Bind the platform secret configuration (used to read `apiKey/baseUrl`, etc.) |
| Homepage Title | Homepage title is split into “before” and “after” parts for layout/operation flexibility |
| Watermark | Whether to enable watermark on generated images |
| Model Configuration | Maintain model list: model name, display name, enabled flag, points per generation (`0` means free) |

#### 2. Style Case Management

Path: `Console → Banana Paint → Style Cases`

- Add style cases: Configure name, description, prompts, example images, whether to display, etc.
- Edit style cases: Update sort weight, description, and images.
- Control display: Control whether a style is displayed on the frontend, sort priority, etc.
- Batch operations: batch enable/disable and batch delete are supported.

#### 3. Generation Records Management

Path: `Console → Banana Paint → Generation Records`

- View user generation records and status.
- Support filtering by user, time, status, etc.
- Perform deletion and other operations as needed.

---

## Points System

Banana Paint extension uses a points-based billing system (controlled by “model configuration”):

- Each model can configure points per generation via `pointsConsumption`.
- When `pointsConsumption = 0`, the model is free.
- The system checks user balance before generation; if insufficient, it returns “Insufficient points, please recharge and try again”.

---

## FAQ

### Q1: What to do if image generation fails

Possible causes and troubleshooting suggestions:

- Check if the network connection is normal.
- Check if backend configuration is complete (model, API key, billing rules, etc.).
- If points billing is enabled, confirm whether the user's points balance is sufficient.
- Try simplifying prompt content, avoiding descriptions that are too complex or beyond the model's capability range.

### Q2: Generation results differ significantly from expectations

Optimization suggestions:

- Use more specific and detailed prompts, clearly describing the subject, style, scene, and lighting.
- Upload clear, high-quality reference images as much as possible.
- For scenarios like line art coloring and HD restoration, ensure the original image quality is sufficient.
- Generate multiple times and compare to select results that better meet your needs.

### Q3: How to design a good style case

Recommended steps:

1. Clarify the typical use case corresponding to the style (such as product packaging, character design drafts, etc.).
2. Prepare high-quality example images and write concise and clear Chinese descriptions.
3. Format English prompts or multi-line prompts properly for easy maintenance and reuse later.
4. Test multiple times in the test environment to ensure stable generation results before going live.

### Q4: Can generated images be used commercially

Please confirm the terms of use and copyright statements according to the specific image generation service provider you integrate with and actual business scenarios.  
It is generally recommended to inform end users about relevant compliance and copyright risks at the platform level.

### Q5: How to troubleshoot online issues

- Prioritize checking error status and error messages in the backend "Generation Records" list.
- Check error stacks related to image generation API calls in server logs.
- Check the latest configuration and code release records to confirm if it's caused by configuration changes.

---

## License

This project is released under the BuildingAI License and can only be used and developed within the BuildingAI ecosystem in accordance with relevant agreements.

---

## Contact Us

- App Store: [https://www.buildingai.cc/plugin](https://www.buildingai.cc/plugin)
- Author: BuildingAI Teams-dserha

<p align="center">
  <strong>Let AI be your painting assistant, creating more inspiration with less time.</strong>
</p>

