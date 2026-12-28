# Django, etapa 1: projeto inicial

Ponto de partida da aula sobre **models** do Django. O projeto já está configurado, com os aplicativos `helloworld` e `website` registrados, mas ainda não possui nenhum model: essa parte é sua.

## O que você vai aprender

- Reconhecer a estrutura de um projeto Django
- Executar as migrations iniciais e acessar o painel administrativo
- Preparar o ambiente para criar o primeiro model

## Como executar

**Requisito:** Python 3.10 ou superior.

```bash
git clone https://github.com/rodrygofesantos/aula_model.git
cd aula_model
python -m venv .venv
```

Ative o ambiente virtual: `.venv\\Scripts\\activate` no Windows ou `source .venv/bin/activate` no Linux e no macOS. Em seguida:

```bash
pip install "django==5.0.4"
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Acesse http://localhost:8000/admin e entre com o usuário que você criou.

## Desafio

Em `helloworld/models.py`, crie um model `Funcionario` com nome, sobrenome, CPF, tempo de serviço e remuneração. Depois, compare a sua solução com a etapa 2.

## Continue na trilha

Próximo passo: [helloworld-model2](https://github.com/rodrygofesantos/helloworld-model2). Veja todas as trilhas no [perfil](https://github.com/rodrygofesantos).

**Prof. Rodrigo Fernandes dos Santos**
