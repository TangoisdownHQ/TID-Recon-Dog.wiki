# Welcome to the TID-Recon-Dog wiki!

```
🧠 TID-Recon-Dog Installation & Integration Wiki
🖥️ 1. Installing on Linux
🧱 Prerequisites:
Node.js v18+

npm

git

🧩 Setup:
bash
Copy
git clone https://github.com/TangoisdownHQ/TID-Recon-Dog.git
cd TID-Recon-Dog
npm install
npx tsc
node dist/index.js
🪟 2. Installing on Windows
🛠️ Prerequisites:
Node.js

[Git](https://git-scm.com/)

[LM Studio](https://lmstudio.ai/) (Optional for local AI)

🧩 Setup:
bash
Copy
git clone https://github.com/TangoisdownHQ/TID-Recon-Dog.git
cd TID-Recon-Dog
npm install
npx tsc
node dist/index.js
💡 Use PowerShell or Git Bash to run commands.

🐳 3. Installing via Docker
🧱 Requirements:
Docker

Docker Compose

📦 Setup:
bash
Copy
docker-compose up -d --build
🪪 View logs:
bash
Copy
docker logs -f tid-recon-dog
☁️ 4. Deploying on Kubernetes Cluster
🧱 Requirements:
Kubernetes cluster (Minikube, EKS, GKE, etc.)

kubectl & helm

Docker image of this repo (build or use GitHub Registry)

⚙️ Sample deployment.yaml:
yaml
Copy
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tid-recon-dog
spec:
  replicas: 1
  selector:
    matchLabels:
      app: tid-recon-dog
  template:
    metadata:
      labels:
        app: tid-recon-dog
    spec:
      containers:
      - name: tid-recon-dog
        image: your-docker-repo/tid-recon-dog
        ports:
        - containerPort: 3000
💡 You can expose this using a LoadBalancer or Ingress for public interaction.

🌐 5. Integration in Web Apps / Web Servers
🧠 Purpose:
Simulate decoy APIs/endpoints to detect scans, tampering, injections.

🔌 Example: Express Middleware
ts
Copy
import { respondToIntrusion } from './ai_agents/aiResponder';
app.use(async (req, res, next) => {
  const response = await respondToIntrusion("WEB", req.ip, req.originalUrl);
  console.log(response); // or send to client/log
  next();
});
🔧 Add this middleware to any existing Node.js app to add deception logic.

⚙️ 6. Configuration
Modify src/config/config.ts:

ts
Copy
export const config = {
  services: {
    http: { port: 3000, host: "0.0.0.0" },
    ssh: { port: 2222, host: "0.0.0.0" },
    ftp: { port: 2121, host: "0.0.0.0" },
    postgres: { port: 5432, host: "0.0.0.0" },
  },
  ai: {
    model: "mistral-7b-instruct-v0.3",
    baseURL: "http://localhost:1234/v1",
    apiKey: "not-needed",
  },
};
📁 Use .env for secrets, keys, model paths if needed.

🧪 7. Verify Setup
bash
Copy
curl http://localhost:3000
ssh test@localhost -p 2222
ftp localhost 2121
psql -h localhost -p 5432 -U fake_user
🧠 AI Models
Mistral

TinyLlama

GPT4All

LM Studio / Ollama / OllamaHub

Compatible with OpenAI-like endpoints
