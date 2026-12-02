# BiciGO — Backend: Development Evidence for Sprint Review

Periodo: 13/11/2026 (inicio provisional) al 02/12/2026. Fechas de autoría en horario de Lima (UTC-5). Se utiliza develop como rama de referencia, y los mensajes originales de GitHub sin traducción. El SHA abreviado enlaza al commit completo.

## Historial de develop (10 commits)

Último SHA verificado: [6e25df1a911a03266f579c3f4c06b1070fb93df4](https://github.com/Startup-Chapa/backend-bicigo/commit/6e25df1a911a03266f579c3f4c06b1070fb93df4).

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Authored on (Date) | GitHub User |
|---|---|---|---|---|---|---|
| Startup-Chapa/backend-bicigo | develop | [6e25df1](https://github.com/Startup-Chapa/backend-bicigo/commit/6e25df1a911a03266f579c3f4c06b1070fb93df4) | Merge pull request #10 from Startup-Chapa/feature/jwt-iam | feat:add post bicycke to this branch | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | develop | [a9a480a](https://github.com/Startup-Chapa/backend-bicigo/commit/a9a480a442ee3058c7893047449fd3ce6c7363af) | feat:add post bicycke to this branch | — | 02/12/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | develop | [91c5bb5](https://github.com/Startup-Chapa/backend-bicigo/commit/91c5bb52a29bfcc349dbe6112527e88e9ffc85ae) | feat(IAM): add BCrypt hashing, role validation and JWT authorization | - Hash passwords with BCrypt on registration and verify them on sign-in, transparently re-hashing legacy plain-text rows.; - Add UserRole value object validating USER/OPERATOR/ADMIN; self-registration always creates USER and role changes require ADMIN.; - Add ICurrentUserProvider and protect user endpoints: GET /users is staff-only, detail/update is self-or-staff, delete is self-or-ADMIN.; - Extract JWT authentication setup into JwtAuthenticationExtensions and add GET /users/me. | 01/12/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | develop | [8872e92](https://github.com/Startup-Chapa/backend-bicigo/commit/8872e92e20b074fd27698ddc953a527cce20bb8a) | Merge pull request #9 from Startup-Chapa/feature/jwt-iam | Feature/jwt iam | 29/11/2026 | TheEngineEdu |
| Startup-Chapa/backend-bicigo | develop | [ac2acde](https://github.com/Startup-Chapa/backend-bicigo/commit/ac2acdead5ae4fdfc33745943301d6284eda9360) | fix:add jwt for execution backend | — | 28/11/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | develop | [ff140da](https://github.com/Startup-Chapa/backend-bicigo/commit/ff140daf423d3ecd89cdefe70c8e0e3178f04c96) | feat(Iam): keep JWT simple without password hashing | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | develop | [708ba64](https://github.com/Startup-Chapa/backend-bicigo/commit/708ba6475349a985cdfa6763bd40170c7f0e9e8a) | chore(local): use local MySQL connection | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | develop | [c4b5a57](https://github.com/Startup-Chapa/backend-bicigo/commit/c4b5a573e297c7890331b1b1edadbe4fc15da51c) | chore(EFC): use migrations only and regenerate initial migration | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | develop | [591f26c](https://github.com/Startup-Chapa/backend-bicigo/commit/591f26c6939ac5aadb840a36428ebc13607ff27d) | fix(Iam): resolve BCrypt namespace conflict | — | 27/11/2026 | JuanDPAUC |
| Startup-Chapa/backend-bicigo | develop | [63311ff](https://github.com/Startup-Chapa/backend-bicigo/commit/63311ff2fa6e3c1ed55d82b25be80f913a61e8f9) | feat(Iam): add JWT authentication | — | 27/11/2026 | JuanDPAUC |

## Evidencia complementaria: merge exclusivo de main

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Authored on (Date) | GitHub User |
|---|---|---|---|---|---|---|
| Startup-Chapa/backend-bicigo | main | [de7ce05](https://github.com/Startup-Chapa/backend-bicigo/commit/de7ce055c3d644d6442cf8045ea94be7c50bf3c7) | Merge pull request #11 from Startup-Chapa/develop | Develop | 02/12/2026 | TheEngineEdu |

Este merge no se contabiliza dentro de develop. Los commits acreditan cambios de código, no pruebas aprobadas ni despliegues exitosos.

[Volver al resumen](README.md)
