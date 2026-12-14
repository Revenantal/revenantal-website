FROM node:24.24.0-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4
ENV NODE_ENV=production
WORKDIR /app
COPY .cache/live/ /app/
# A new named volume mounted here takes this owner, so the job can write live.json.
RUN mkdir /data && chown 10001:10001 /data
USER 10001:10001
CMD ["node", "/app/main.mjs"]
