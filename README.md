# WordPress — CV de Ricardo Paiva

Projeto individual da **Ficha Laboratorial nº 6** (Engenharia de Software — ISCTE 2026/2027): aplicação multi-contentor em Docker Compose com **WordPress**, **MySQL** e **phpMyAdmin**, apresentando o CV de Ricardo Paiva.

## Portas e URLs

| Serviço | Porta | URL |
| :--- | :--- | :--- |
| **WordPress (Site / CV)** | `80` | http://localhost |
| **WordPress Admin (`wp-admin`)** | `80` | http://localhost/wp-admin |
| **phpMyAdmin** | `8081` | http://localhost:8081 |

## Credenciais de Acesso

### WordPress (`wp-admin`)
* **Utilizador:** `ricardopaiva`
* **Password:** `Iscte2026!`

## Como executar

Coloque o ficheiro `.env` na raiz do projeto (com `MYSQL_ROOT_PASSWORD`, `MYSQL_USER` e `MYSQL_PASSWORD`) e execute:

```bash
docker compose up -d
```

## Estrutura do repositório

```text
WordPress/
├── docker-compose.yml   # Configuração dos contentores WordPress, MySQL e phpMyAdmin
├── db/
│   └── backup.sql       # Dump da base de dados WordPress (mysqldump)
├── wp-content/          # Temas, plugins e uploads (inclui o CV em PDF)
└── README.md            # Documentação, porta, utilizador e password do wp-admin
```
