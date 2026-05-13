# BruTCC

## Ambiente Python com venv

1. Instale o [Python 3.11.15](https://www.python.org/downloads/) no seu sistema.

![alt text](image.png)

2. Crie o ambiente virtual na raiz do projeto:

   ```bash
   python3.11 -m venv .venv
   ```

3. Ative o ambiente virtual:

   ```bash
   source .venv/bin/activate
   ```

4. Verifique o Python ativo:

   ```bash
   python --version
   ```

## Instalar dependências

1. Atualize `pip`:

   ```bash
   python -m pip install --upgrade pip
   ```

2. Instale os pacotes do `requirements.txt`:

   ```bash
   pip install -r requirements.txt
   ```

## Observação

- Execute os comandos a partir da raiz do repositório.
- Se precisar usar outra versão 3.11, substitua `3.11.15` pela versão disponível.
