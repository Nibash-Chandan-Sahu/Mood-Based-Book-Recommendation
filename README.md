# Mood-Based Book Recommendation Agent
An intelligent book recommendation system powered by Google's Gemini AI that suggests personalized books based on your current mood.

## Features
- **Mood-based recommendations**: Get 3 tailored book suggestions based on how you're feeling
- **Comprehensive book information**: Each recommendation includes title, author, genre, rating, reviews and description
- **AI-powered insights**: Receive thoughtful explanations for why each book matches your mood
- **RESTful API**: FastAPI-powered web service for easy integration
- **Easy-to-use CLI**: Simple command-line interface for quick recommendations



## Project Structure
```
.
├── app.py                         # FastAPI web service
├── book_recommendation_agent.py   # Main agent implementation
├── models.py                      # Pydantic data models
├── requirements.txt               # Project dependencies
├── README.md                      # This file
└── .gitignore                     # Git ignore configuration
```

## Technologies Used:
- **FastAPI**: Modern web framework for building APIs
- **Uvicorn**: ASGI server for running the FastAPI application
- **Pydantic**: Data validation and settings management
- **PydanticAI**: Framework for building type-safe AI agents
- **Google Gemini**: Large language model for generating recommendations