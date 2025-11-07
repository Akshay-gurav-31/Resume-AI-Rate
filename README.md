# Smart Resume Evaluator

An AI-powered web application that analyzes resumes and provides detailed skill evaluations with ratings. This tool helps job seekers understand their strengths and identify areas for improvement in their resumes.

## Features

- Upload resumes in PDF, DOC, DOCX, or TXT formats
- AI-powered analysis using Google's Gemini API
- Detailed skill evaluation with ratings from 0-100
- Professional score visualization
- Responsive design for all devices

## Technology Stack

### Frontend
- **HTML5**: Structure and content markup
- **CSS3**: Styling and responsive design with professional blue color scheme
- **JavaScript**: Client-side functionality and API integration

### Backend/API
- **Google Gemini API**: AI model for resume analysis
- **Gemini 2.0 Flash Model**: Fast and efficient language model for content evaluation

## How It Works

1. **Resume Upload**: Users upload their resume in supported formats (PDF, DOC, DOCX, TXT)
2. **Text Extraction**: The application extracts text content from the uploaded resume
3. **AI Analysis**: The extracted text is sent to Google's Gemini API for analysis
4. **Skill Evaluation**: The AI model evaluates technical skills, tools, and soft skills
5. **Results Display**: Ratings and analysis are displayed in an easy-to-understand format

## API Integration

This application uses Google's Gemini API with the Gemini 2.0 Flash model for AI-powered resume analysis. The model is specifically prompted to:

- Identify technical skills
- Evaluate tools and platforms experience
- Assess soft skills
- Provide overall rating
- Generate detailed summary

## Model Information

- **Model**: Gemini 2.0 Flash
- **Provider**: Google AI
- **Purpose**: Resume skill analysis and evaluation
- **Output Format**: JSON with structured skill ratings and summary

## File Structure

```
project/
├── index.html          # Main HTML structure
├── styles.css          # All styling and responsive design
├── script.js           # JavaScript functionality and API integration
└── README.md           # This file
```

## Setup Instructions

1. Clone or download the project files
2. Open `index.html` in a web browser
3. No additional setup required - works locally

## Usage

1. Click "Browse Files" or drag and drop your resume
2. Click "Analyze Resume" button
3. View your skill evaluation results

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Security

- Resume content is processed securely via Google's API
- No data is stored on any servers
- All processing happens in real-time

## Customization

To customize the application:

1. **Colors**: Modify the CSS variables in `styles.css`
2. **API Key**: Update the Gemini API key in `script.js`
3. **Prompts**: Modify the AI prompt in `script.js` for different analysis approaches

## Support

For issues or questions, please check the browser console for error messages and ensure you have a working internet connection for API access.