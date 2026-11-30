# Internship Project Report – Youtube Video Sharing Platform

## 1. Project overview

**Project title:** Youtube – Video Sharing Platform  
**Project type:** Full-stack web application (educational internship project)

The project is a video-sharing web application built to practise frontend development, API integration, authentication concepts and database-backed features. It is an independent learning project and is not affiliated with YouTube or Google.

## 2. Objectives

- Build a responsive multi-page web interface.
- Practise reusable React components and TypeScript in a Next.js application.
- Understand client/server communication through REST APIs.
- Model application data using MongoDB and Mongoose.
- Explore Firebase authentication.
- Learn deployment of a frontend and backend as separate services.

## 3. Technology stack

| Technology | Role in this project |
|---|---|
| HTML | Web document structure and semantics |
| CSS | Styling, layouts, responsive presentation and animation |
| JavaScript | Application behaviour and API interactions |
| React | Reusable user-interface components |
| TypeScript | Typed Next.js pages and components |
| Next.js | Frontend framework and page routing |
| Redux | Included in the learning roadmap; not currently integrated |
| Node.js | Backend JavaScript runtime |
| Express | REST API framework |
| MongoDB / Mongoose | Document database and data models |
| Firebase Authentication | Authentication integration in the frontend |

## 4. Application modules

The source repository contains frontend routes for the homepage, channel, history, liked videos, search, Watch Later and video playback. Reusable components cover navigation, sidebar, video cards/grid, video information, comments, channel views and video upload UI. The backend contains route/controller/model groups for users, videos, likes, Watch Later, history and comments.

## 5. High-level architecture

```text
Browser
  |
  v
Next.js + React + TypeScript frontend
  |
  | HTTP requests
  v
Express REST API
  |
  +---- MongoDB (Mongoose models)
  |
  +---- Local upload directory (development only; replace with persistent storage)

Firebase Authentication is configured in the frontend.
```

## 6. Learning sequence

1. HTML basics.
2. CSS foundations and modern layouts.
3. CSS Grid and animation.
4. JavaScript basics.
5. React fundamentals.
6. Redux overview.
7. Next.js with TypeScript.
8. Navigation and homepage.
9. Video page and video player.
10. History, liked videos and Watch Later.
11. Channel page and channel dialogue.
12. Search page.
13. Backend setup and API structure.
14. User, channel and video data modelling.
15. Firebase integration.
16. Video API and upload workflow.
17. Like/dislike, Watch Later and comments integration.
18. Deployment and testing.

## 7. Testing checklist

- [ ] Frontend starts locally.
- [ ] Next.js production build completes.
- [ ] Backend health endpoint responds.
- [ ] MongoDB connection succeeds.
- [ ] Firebase authentication works with configured domains.
- [ ] Homepage and navigation load correctly.
- [ ] Video playback works for available media.
- [ ] Search returns expected results.
- [ ] Channel pages load.
- [ ] Likes/dislikes persist correctly.
- [ ] Watch Later and history persist correctly.
- [ ] Comments can be created and retrieved.
- [ ] Uploads use persistent storage before production use.
- [ ] Frontend and backend deployments communicate correctly.

## 8. Limitations and future scope

The current backend stores uploaded media on local disk. Hosted deployments require persistent object storage. The permissive CORS configuration should be restricted to trusted origins. Redux is not integrated in the current source. Each feature should be verified against the deployed backend before being described as complete. Future work can add role-based authorization, validation, rate limiting, robust upload storage, automated tests, accessibility improvements and monitoring.

## 9. Conclusion

This project provides practical exposure to a full-stack JavaScript/TypeScript workflow, including component-based frontend development, REST API design, database modelling, authentication integration and deployment. The project can be extended through testing and production-focused improvements.

## 10. Student details to complete before submission

- Student name: ______________________________
- Institution: _________________________________
- Internship organisation: _____________________
- Internship duration: _________________________
- Mentor / supervisor: _________________________
- Submission date: _____________________________
