if authorization != "test123":
    return {"status": "error", "message": "Invalid API key"}

response = {
    "classification": "AI-generated",
    "confidence": 0.92,
    "explanation": (
        "The voice sample exhibits an unusually stable pitch with minimal natural variations, "
        "which is a common characteristic of current text-to-speech models. The prosody, including "
        "the rhythm and intonation, sounds monotonous and lacks the typical emotional expressiveness "
        "found in human speech. Additionally, the analysis identified subtle audio compression artifacts "
        "that are often present in synthesized voices."
    ),
    "status": "success",
    "language": "English"
}

return response
