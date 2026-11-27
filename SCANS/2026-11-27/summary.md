# Scan Summary — 2026-11-27 (Baseline)

1. **Data/hora e janela:** `2026-11-27T18:52:00Z` | Janela retrospectiva de baseline: `2025-10-07T00:00:00Z` até `2026-11-27T18:52:00Z`.
2. **Repositórios investigados:** 25 repositórios na conta `marcusmaglia-dot` (públicos e privados). `n8n-docs` marcado como excluído de scans futuros por ser fork/documentação estática sem atividade desde `2025-10-07`.
3. **Fontes consultadas:** GitHub REST API (`gh repo list`, `commits`, `releases`, `actions/runs`).
4. **Limitações:**
   - `vaga_viverde_IA_floripa` está com `default_branch` vazio (sem commits).
   - `PsicoSaaS` apresenta 3 execuções recentes de `CI Pipeline` com status `failure` (não há evidência de deploy confirmado neste scan).
5. **Resumo executivo:**
   Esta é a execução **baseline** do `dev_evolution`. Foram inventariados 25 repositórios. Como análise retrospectiva explícita (outubro–novembro/2026), destacam-se entregas concretas em visão computacional/tipografia (`fonts`), SaaS de saúde mental (`PsicoSaaS`), automação/fallback de APIs (`SuperMappa`), estimativa de IA em edge (`-AI-Edge-Estimator`) e IoT (`ESP32-CONTROLLER_Francis_Refrigerator_Switcher`).
6. **Novidades de relevância (retrospectiva):**
   - **Alta:**
     - `fonts` (`51c7c18`, `2026-11-23`): pipeline de visão computacional, fontes `AnoDragonDisplay` (Regular e Core) e espécime interativo.
     - `PsicoSaaS` (`0ddb2d7`, `2026-11-25`, privado): correção no fluxo de onboarding por link de convite para psicólogos.
     - `SuperMappa` (`cb9f69b`, `2026-10-28`): fallback de credenciais, busca em cascata de endpoints e diagnóstico transparente de rotas.
     - `-AI-Edge-Estimator` (`2910dbb`, `2026-10-28`): inicialização do projeto AI Edge Estimator.
   - **Média:**
     - `ESP32-CONTROLLER_Francis_Refrigerator_Switcher` (`8fe9156`, `2026-10-30`, privado): criação de `Tester_PRD_TOD.md`.
     - `Site-Barbara-Maglia` (`6db86be`, `2026-10-27`, privado): imagens de capa para posts do blog.
     - `App_Apuracao` (`dd1f841`, `2026-10-27`): adição de README com detalhes de setup.
   - **Baixa:**
     - `dev_evolution` (`08b2d08`, `2026-11-27`): commit inicial.
     - `portfolio-studioia360` (`4dcbdb6`, `2026-10-20`): favicon e metadados visuais.
7. **Recomendações para os 4 destinos:**
   - **LinkedIn Posts:** Draft criado para `fonts` (pipeline de visão computacional + tipografia).
   - **Experiência Profissional:** Avaliação registrada em `LINKEDIN/professional_experience/2026-11-27_experience_evaluation.md` (`NEEDS_CONFIRMATION` para `PsicoSaaS` e `PROJECT_SECTION` para `fonts` / `SuperMappa`).
   - **GitHub READMEs:** Proposta de atualização do README de perfil (`marcusmaglia-dot`) criada em `GITHUB_PROFILE/profile_readme_updates/2026-11-27_profile_readme_proposal.md`.
   - **Conteúdo Audiovisual:** Roteiro YouTube criado para `fonts` em `SOCIAL_CONTENT/youtube/2026-11-27_fonts_cv_pipeline_script.md`.
8. **Drafts criados:**
   - `LINKEDIN/posts/2026-11-27_fonts_cv_pipeline.md` (`AWAITING_USER_REVIEW`)
   - `LINKEDIN/professional_experience/2026-11-27_experience_evaluation.md` (`NEEDS_CONFIRMATION`)
   - `GITHUB_PROFILE/profile_readme_updates/2026-11-27_profile_readme_proposal.md` (`AWAITING_USER_REVIEW`)
   - `SOCIAL_CONTENT/youtube/2026-11-27_fonts_cv_pipeline_script.md` (`AWAITING_USER_REVIEW`)
9. **Pendências/confirmações:**
   - Confirmar datas, modalidade e vínculo de `PsicoSaaS` antes de sugerir adição como experiência no LinkedIn.
   - Investigar falhas do `CI Pipeline` em `PsicoSaaS`.
10. **Checkpoint:** Baseline inicial gravado em `STATE/last_successful_scan.json` (`2026-11-27T18:52:00Z`).
