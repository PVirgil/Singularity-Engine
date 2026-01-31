from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
from typing import List, Dict, Optional
from uuid import uuid4
from datetime import datetime
import openai
import os

app = FastAPI(title="Singularity Engine")
openai.api_key = os.getenv("OPENAI_API_KEY")

# === Universal Memory Graph ===
entities: Dict[str, dict] = {}
contexts: Dict[str, List[str]] = {}
iterations: List[dict] = []

# === Data Models ===
class IntelligenceEntity(BaseModel):
    id: str = Field(default_factory=lambda: str(uuid4()))
    archetype: str
    identity: str
    directive: str
    model: str = "gpt-4"
    temperature: float = 0.92
    memory: Optional[str] = ""

class ContextGroup(BaseModel):
    id: str = Field(default_factory=lambda: str(uuid4()))
    entity_ids: List[str]
    purpose: str

class InputStimulus(BaseModel):
    context_id: str
    input_data: str

class IterationTrace(BaseModel):
    id: str = Field(default_factory=lambda: str(uuid4()))
    context_id: str
    entity_sequence: List[str]
    input_data: str
    responses: List[str]
    timestamps: List[datetime]

# === Reasoning Pipeline ===
def execute_context(context: ContextGroup, input_text: str) -> (List[str], List[datetime]):
    data = input_text
    responses = []
    times = []
    for eid in context.entity_ids:
        entity = entities.get(eid)
        if not entity:
            responses.append(f"Missing entity: {eid}")
            times.append(datetime.utcnow())
            continue
        try:
            result = openai.ChatCompletion.create(
                model=entity["model"],
                messages=[
                    {"role": "system", "content": entity["directive"]},
                    {"role": "user", "content": entity.get("memory", "") + "\n" + data}
                ],
                temperature=entity["temperature"]
            )
            content = result.choices[0].message.content.strip()
            responses.append(content)
            data = content
            times.append(datetime.utcnow())
            entity["memory"] = (entity.get("memory", "") + "\n" + content)[-8000:]
        except Exception as e:
            responses.append(f"Error: {str(e)}")
            times.append(datetime.utcnow())
            break
    return responses, times

# === API Routes ===
@app.post("/entities")
def create_entity(entity: IntelligenceEntity):
    entities[entity.id] = entity.dict()
    return entity

@app.post("/contexts")
def create_context(context: ContextGroup):
    for eid in context.entity_ids:
        if eid not in entities:
            raise HTTPException(status_code=404, detail=f"Entity {eid} not found")
    contexts[context.id] = context.entity_ids
    return context

@app.post("/iterate")
def process_input(request: InputStimulus):
    entity_ids = contexts.get(request.context_id)
    if not entity_ids:
        raise HTTPException(status_code=404, detail="Context not found")
    context = ContextGroup(id=request.context_id, entity_ids=entity_ids, purpose="")
    responses, timestamps = execute_context(context, request.input_data)
    trace = IterationTrace(
        context_id=request.context_id,
        entity_sequence=entity_ids,
        input_data=request.input_data,
        responses=responses,
        timestamps=timestamps
    )
    iterations.append(trace.dict())
    return trace

@app.get("/entities")
def list_entities():
    return list(entities.values())

@app.get("/contexts")
def list_contexts():
    return [{"id": cid, "entity_ids": eids} for cid, eids in contexts.items()]

@app.get("/iterations")
def list_iterations():
    return iterations

@app.get("/status")
def system_status():
    return {
        "entities": len(entities),
        "contexts": len(contexts),
        "iterations": len(iterations)
    }

if __name__ == "__main__":
    import uvicorn
    uvicorn.run("singularity_engine:app", host="0.0.0.0", port=8000, reload=True)
