# Bloc Notas AI

Aplicación web para escribir notas y trabajar con ellas usando inteligencia artificial: resumir, reescribir y sacar la lista de tareas.

![Una nota con sus tareas extraídas](docs/pantalla.jpg)

## Tecnologías

- **Pantalla:** Next.js 14, React y TypeScript.
- **Servidor:** Python y FastAPI.
- **IA:** API de OpenAI. Sin clave funciona en modo de prueba, con respuestas simuladas.

## Cómo probarlo

Servidor, en una terminal:

```bash
git clone https://github.com/Cofrade/Bloc-Notas-AI.git
cd Bloc-Notas-AI/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Pantalla, en otra terminal:

```bash
cd Bloc-Notas-AI/frontend
npm install
npm run dev
```

Abre http://localhost:3000. Para usar la IA real, escribe tu clave en `backend/.env` y cambia `AI_PROVIDER` a `openai`.

## Límites

Las notas se guardan en memoria y se pierden al cerrar el servidor. El siguiente paso es una base de datos.
