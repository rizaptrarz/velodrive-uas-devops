FROM postgres:16-alpine

ENV POSTGRES_DB=velodrive_db
ENV POSTGRES_USER=postgres
ENV POSTGRES_PASSWORD=user1234

COPY 01-dbvelo.sql /docker-entrypoint-initdb.d/01-dbvelo.sql
COPY 02-add_vehicle_service_schedule.sql /docker-entrypoint-initdb.d/02-add_vehicle_service_schedule.sql

EXPOSE 5432
