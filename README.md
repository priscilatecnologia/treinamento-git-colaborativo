# Treinamento Git Colaborativo

Projeto exemplo em Python com estrutura de pastas seguindo boas práticas.

- Código em src/ para evitar problemas com imports locais.
- Testes em tests/ com pytest.
- Configurações de formatação e lint (black, isort, flake8, mypy).
- GitHub Actions para executar testes em CI.

Como usar
1. Crie e ative um ambiente virtual:
   - python -m venv .venv
   - source .venv/bin/activate  # macOS / Linux
   - .venv\Scripts\activate     # Windows

2. Instale dependências de desenvolvimento:
   - pip install -r requirements-dev.txt

3. Rodar testes:
   - pytest

4. Formatar:
   - black src tests

Estrutura
- src/treinamento: código fonte do pacote
- tests/: testes unitários
- docs/: documentação adicional
- .github/workflows: CI

Contribuições são bem-vindas — veja CONTRIBUTING.md para orientações.