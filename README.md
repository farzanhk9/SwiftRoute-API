import pyshorteners
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import uvicorn

app = FastAPI(title="SwiftRoute API")

class URLRequest(BaseModel):
    url: str

@app.post("/shorten")
async def shorten_url(request: URLRequest):
    """
    Smartly shortens a long URL using the TinyURL engine.
    """
    try:
        s = pyshorteners.Shortener()
        short_url = s.tinyurl.short(request.url)
        return {
            "original_url": request.url,
            "short_url": short_url,
            "status": "success"
        }
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
