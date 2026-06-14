# Finance Tracker

A personal finance tracker built with React and Vite. Track income and expenses, filter by type and category, and manage transactions in a clean modern UI.

## Features

- Add and delete income/expense transactions
- Filter transactions by type and category
- Live summary of total income, expenses, and balance
- Color-coded amounts for quick scanning

## Tech Stack

- React 19
- Vite 7
- nginx (production serving)
- Docker + Kubernetes (deployment)

---

## Local Development

**Prerequisites:** Node.js 20+

```bash
npm install
npm run dev        # http://localhost:5173
```

Other commands:

```bash
npm run build      # production build → dist/
npm run preview    # preview the production build locally
npm run lint       # run ESLint
```

---

## Docker

**Build and run locally:**

```bash
docker build -t finance-tracker .
docker run -p 8080:80 finance-tracker
# open http://localhost:8080
```

**Push to Docker Hub:**

```bash
docker build -t ermin700/finance-tracker:latest .
docker push ermin700/finance-tracker:latest
```

---

## Kubernetes Deployment

The `k8s/` directory contains three manifests:

| File | Purpose |
|---|---|
| `deployment.yaml` | 2-replica Deployment |
| `service.yaml` | ClusterIP Service on port 80 |
| `ingress.yaml` | nginx Ingress on `finance.local` |

### Prerequisites

- A running Kubernetes cluster
- [nginx Ingress Controller](https://kubernetes.github.io/ingress-nginx/) installed
- Image pushed to Docker Hub (see above)

### Deploy

1. Update the image name in `k8s/deployment.yaml`:

```yaml
image: ermin700/finance-tracker:latest
```

2. Apply all manifests:

```bash
kubectl apply -f k8s/
```

3. Verify everything is running:

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

### Local cluster access (minikube / kind)

Add the ingress IP to your hosts file:

```bash
echo "$(kubectl get ingress finance-tracker -o jsonpath='{.status.loadBalancer.ingress[0].ip}') finance.local" | sudo tee -a /etc/hosts
```

Then open `http://finance.local` in your browser.

---

## Project Structure

```
├── src/
│   ├── App.jsx                      # Root component — state and layout
│   ├── App.css                      # Global styles
│   └── components/
│       ├── Summary.jsx              # Income / Expenses / Balance cards
│       ├── AddTransaction.jsx       # Add transaction form
│       └── TransactionList.jsx      # Filter controls and transactions table
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── Dockerfile
├── nginx.conf
└── index.html
```
