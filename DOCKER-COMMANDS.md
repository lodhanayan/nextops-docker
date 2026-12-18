# NextOps Docker commands (Codespaces)

## 1. Network
docker network create nextops-net

## 2. Database
docker run -d --name nextops-db --network nextops-net \
  -e POSTGRES_USER=nextops -e POSTGRES_PASSWORD=<DB_PASSWORD> -e POSTGRES_DB=nextops \
  -v $(pwd)/nextops-database:/docker-entrypoint-initdb.d:ro \
  -p 5432:5432 postgres:16
docker exec nextops-db psql -U nextops -d nextops -c '\dt'

## 3. Backend (query service)
docker build -t nextops-backend:v1 ./nextops-query-service
docker run -d --name nextops-backend --network nextops-net -p 8000:8000 \
  -e DATABASE_URL=postgresql://nextops:<DB_PASSWORD>@nextops-db:5432/nextops \
  nextops-backend:v1
curl localhost:8000/health

## 4. Frontend (dashboard)
docker build -t nextops-frontend:v1 \
  --build-arg VITE_API_BASE_URL=https://${CODESPACE_NAME}-8000.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN} \
  ./nextops-dashboard
docker run -d --name nextops-frontend --network nextops-net -p 8080:80 nextops-frontend:v1
curl -I localhost:8080

## Check / stop
docker ps
docker rm -f nextops-frontend nextops-backend nextops-db
