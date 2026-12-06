# STT API

> **Language:** [한국어](../../STT_API_PROTOCOL.md) | English

BASE URL: http://100.100.53.32:8000   

**Both APIs provide the exact same functionality.**    
Please use whichever is more convenient for your client environment.
- Note: Please send audio at 16kHz. 
- (The model in use internally resamples to 16kHz. If you use 48kHz, unnecessary resampling occurs and increases latency.)


## 1. WAV Upload Version 
POST http://100.100.53.32:8000/stt    
1. Uses multipart format.   
2. Send a .wav (16kHz) file with the name `file`. 
3. (When using Unreal Engine) Record from microphone -> convert to wav -> call API 

## 2. Binary Stream Version
POST http://100.100.53.32:8000/stt_pcm   
1. Uses application/octet-stream format.  
2. Send the raw byte[] byte array directly in the Body.
3. (When using Unreal Engine) Record from microphone → accumulate raw audio bytes (int16, 16kHz, mono) → call API


## Response Format
Since both endpoints provide the same functionality, they return the same data. 

```
{
    "transferText": " What are those monsters? Give me a hand here."
}
```
