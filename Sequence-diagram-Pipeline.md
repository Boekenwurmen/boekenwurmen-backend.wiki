# CI/CD Pipeline
Dit diagram toont de automatische deployment flow:

1. Code Push → Developer pusht naar GitHub, pipeline start automatisch
1. Build → TypeScript, SvelteKit en Prisma worden gecompileerd
1. Test → Unit, integratie en E2E tests worden uitgevoerd
1. Docker → Bij succes worden images gebouwd en naar de registry gepusht
1. Deploy → Productieserver haalt images op, start containers en voert migraties uit
1. Notificatie → Developer krijgt feedback over het resultaat
1. Faalt een test? Dan stopt de pipeline en gaat er niets naar productie.

<img width="1332" height="1942" alt="image" src="https://github.com/user-attachments/assets/cd58cea1-9551-45c1-a5d5-7fa7b96cc685" />
