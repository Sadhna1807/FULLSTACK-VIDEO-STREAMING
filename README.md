# Video Streaming Platform

A full-stack video streaming application where users can upload videos, process them using FFmpeg, and stream them using adaptive streaming.

## Features
- Upload videos
- Video processing using FFmpeg
- Adaptive video streaming (HLS)
- Responsive video player
- API testing using Postman

## Tech Stack
- Frontend: React
- Backend: Node.js, Express
- Video Processing: FFmpeg
- Streaming: HLS
- API Testing: Postman

## Architecture
User → React → API → Server → FFmpeg → HLS Files → Video Player

## Setup (Local)
1. Clone the repository  
2. Install dependencies  
   npm install  
3. Install FFmpeg on your system  
4. Run backend server  
   npm start  
5. Run frontend  
   npm run dev  

## Screenshots
(Add screenshots of your app here)

## What I Learned
- How video streaming works
- Using FFmpeg for video encoding
- Handling large file uploads
- Testing APIs with Postman

## Future Improvements
- Add authentication
- Use cloud storage (AWS S3)
- Add CDN for faster streaming