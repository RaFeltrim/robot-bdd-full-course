# robot-bdd-full-course

> **Status (2026-12-17):** material de curso/estudo de BDD com Robot
> Framework. Licença MIT na raiz ([LICENSE](LICENSE)).

Repositório de estudo que reúne um guia de BDD com Robot Framework, o
material de um curso completo (módulos, docs, suíte de exemplo) e um
template reutilizável de projeto. Público-alvo: QA Leads e analistas/
engenheiros de automação que querem estruturar testes de forma
escalável e colaborativa.

## Índice

| Pasta | O que é |
|---|---|
| [`guia-bdd-robot/`](guia-bdd-robot/README.md) | Guia prático: Gherkin + Robot, separação cenário/implementação, CI com GitHub Actions |
| [`guia-bdd-robot/robot-bdd-template/robot-bdd/`](guia-bdd-robot/robot-bdd-template/robot-bdd/) | Template de projeto (features, suites, keywords, resources, requirements) |
| [`robot-bdd-full-course/`](robot-bdd-full-course/README.md) | Curso completo: README detalhado, [`docs/`](robot-bdd-full-course/docs/) (programa, slides, cheatsheet, exercícios), suíte de exemplo em [`tests/`](robot-bdd-full-course/tests/) |
| [`robot-bdd-full-course/external/`](robot-bdd-full-course/external/) | Projetos de referência que fundamentaram o curso (`curso-robot`, `robot-framework-organo`) |

## Conceitos trabalhados

- **BDD/Gherkin**: cenários de negócio legíveis (`tests/features/*.feature`)
  separados da implementação técnica (`tests/steps/`, `tests/test_suites/`).
- **Keywords reutilizáveis**: `resources/` concentra keywords genéricos,
  evitando duplicação entre suítes.
- **Variáveis de ambiente**: `variables/env_variables.py` centraliza URL,
  browser e credenciais de exemplo.
- **Paralelismo**: Pabot para execução paralela das suítes.
- **CI/CD**: pipeline de exemplo em GitHub Actions (ver ressalva abaixo).

## Como rodar (estado atual)

```bash
cd robot-bdd-full-course
pip install -r requirements.txt
robot --outputdir reports tests/
```

Ressalvas honestas sobre o estado atual:

- A suíte de exemplo de login é **didática, não executável como está**:
  depende de Selenium/browser e as keywords/variáveis ainda não estão
  ligadas à suíte (sem import de `login_steps.robot`/SeleniumLibrary).
  Serve como referência de estrutura, não como teste verde.
- O workflow em `robot-bdd-full-course/.github/workflows/ci.yml` está
  **aninhado** numa subpasta, então o GitHub Actions não o executa.
  Idem o `robot.yml` dentro do template.

## Próximos passos planejados

1. Desaninhar `robot-bdd-full-course/` para a raiz via `git mv`
   (preservando histórico), incluindo `.github/` na raiz.
2. Ajustar a suíte de exemplo para rodar ao menos em `--dryrun` sem
   browser, ou trocar o CI por lint de markdown enquanto isso.
3. Conferir os links internos após o move.

Detalhes do curso, módulos e instalação: veja o
[README do curso](robot-bdd-full-course/README.md) e o
[guia](guia-bdd-robot/README.md).
