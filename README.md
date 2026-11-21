# **GeoExpansão Luanda**

**Descrição da plataforma:** Plataforma de monitorização da expansão urbana
através de imagens de satélite e análise geoespacial.

**Identidade:** Monitorização de novas construções, alterações na ocupação do
solo e identificação de áreas potencialmente vulneráveis.

Este repositório usa uma adaptação técnica baseada no código do
[OpenAerialMap](https://github.com/hotosm/OpenAerialMap) e mantém os créditos,
avisos de copyright, dependências e licença
[GNU AGPL v3](./LICENSE.md). O desenvolvimento específico para Luanda incide na
análise multitemporal da expansão urbana; funcionalidades de inteligência
artificial serão avaliadas numa fase posterior.

Esta adaptação para Luanda é mantida por **Pedro Tchandjangombe**.

## Instalação e execução local

### Arquitetura

A execução local usa Docker Compose e reúne os seguintes componentes:

- `frontend`: aplicação React/Vite e interface principal da GeoExpansão Luanda.
- `nginx`: ponto de entrada HTTP e proxy reverso.
- `stac-api`: catálogo STAC baseado em PostgreSQL/pgSTAC.
- `raster`: TiTiler-PgSTAC para renderização de rasters.
- `stac-map`: visualizador adicional do catálogo.
- `uploader-api`: API de carregamento de imagens.
- `uploader-db`: base de dados do uploader.
- `rustfs`: armazenamento S3 compatível para os ficheiros carregados.
- `database`: PostgreSQL com pgSTAC para o catálogo.

O código backend adicional está organizado em
[`backend/`](./backend). Componentes opcionais, como os serviços de tiles
globais e o tilepack worker, são ativados através de perfis do Compose.

### Pré-requisitos

Instale as seguintes ferramentas:

- Git.
- Docker Desktop atualizado, com o motor Linux em execução.
- Docker Compose v2 (`docker compose`, incluído no Docker Desktop).
- Node.js 22 ou superior e pnpm `10.33.2` para desenvolvimento do frontend
  fora do Docker.
- Python 3 e `uv` apenas para ferramentas ou serviços backend executados
  diretamente no host.
- Pelo menos alguns gigabytes livres para imagens Docker, dependências e
  volumes PostgreSQL/RustFS.

Confirme a instalação:

```bash
docker --version
docker compose version
node --version
corepack pnpm --version
```

No Windows, mantenha o Docker Desktop iniciado antes de executar os comandos
seguintes. Os scripts `.sh` do projeto são mantidos com finais de linha LF
através de [`.gitattributes`](./.gitattributes), para funcionarem nos
containers Linux.

### Obter o código

```bash
git clone https://github.com/system-detection/OpenAerialMap-Luanda.git
cd OpenAerialMap-Luanda
```

### Configuração

Para a execução local padrão, não é necessário criar `.env`: o
[`compose.yaml`](./compose.yaml) já define valores locais seguros para
desenvolvimento.

Se precisar de personalizações, crie um `.env` na raiz contendo apenas as
variáveis que deseja substituir. O ficheiro
[`.env.example`](./.env.example) é um modelo de configuração de deployment e
contém valores de produção; não o copie integralmente para uma instalação
local sem rever as URLs.

O uploader tem configurações adicionais em
[`backend/uploader-api/.env.example`](./backend/uploader-api/.env.example).
Não coloque tokens, passwords de produção ou outros segredos no repositório.

### Iniciar a plataforma completa

Na raiz do projeto:

```bash
docker compose up --build
```

Para iniciar em segundo plano:

```bash
docker compose up --build -d
```

Na primeira execução, o Compose pode descarregar imagens base, construir o
frontend e executar migrations. Aguarde até os serviços ficarem `healthy`.
Abra então:

- Aplicação principal: <http://imagery.localhost:8080>
- Alternativa direta ao frontend: <http://localhost:3000>
- API do uploader: <http://localhost:8090>
- Console RustFS: <http://s3.imagery.localhost:8080> ou
  <http://localhost:9001>

O domínio `*.localhost` resolve para `127.0.0.1`; normalmente não é necessário
alterar o ficheiro `hosts`. O endereço recomendado é
`http://imagery.localhost:8080`, pois preserva a mesma estrutura de URLs usada
pelos serviços locais.

Verifique o estado dos containers:

```bash
docker compose ps
```

Verifique os logs:

```bash
docker compose logs -f
docker compose logs -f stac-api
```

Pare os serviços sem apagar os dados:

```bash
docker compose down
```

Para apagar também os volumes locais (operação destrutiva para os dados do
catálogo e do storage):

```bash
docker compose down -v
```

### Dados de exemplo

Depois de iniciar os serviços, o projeto pode importar itens públicos de um
catálogo STAC externo:

```bash
just test populate-prod
```

Para importar uma quantidade diferente:

```bash
POPULATE_ITEMS=50 just test populate-prod
```

Este comando requer o `just` e uma instalação Python compatível. Os assets
mantêm os seus URLs públicos originais; não são copiados para o storage local.

### Perfis opcionais

Para iniciar também os serviços de tiles globais:

```bash
docker compose --profile tms up --build
```

O worker de tilepack é executado sob demanda e não é iniciado como serviço
permanente. Consulte os ficheiros em
[`backend/global-tms/`](./backend/global-tms) e
[`backend/tilepack-api/`](./backend/tilepack-api) antes de usar esses perfis.

### Desenvolvimento do frontend fora do Docker

O Compose já executa o frontend com Vite. Para trabalhar apenas no frontend:

```bash
cd frontend
corepack prepare pnpm@10.33.2 --activate
pnpm install --frozen-lockfile
pnpm dev
```

Para validar tipos e gerar o bundle de produção:

```bash
pnpm build
```

Para executar o linter:

```bash
pnpm lint
```

As variáveis do frontend estão descritas no
[`.env.example`](./.env.example) e no
[`frontend/README.md`](./frontend/README.md). O login Hanko fica
desativado por padrão em localhost; a ativação exige uma origem autorizada
pela instância Hanko.

### Desenvolvimento dos serviços backend

Cada serviço possui o seu próprio `README.md`, `pyproject.toml`, Dockerfile
e, em alguns casos, `compose.yaml`. Consulte, por exemplo:

- [`backend/stac-api/`](./backend/stac-api)
- [`backend/uploader-api/`](./backend/uploader-api)
- [`backend/stac-ingester/`](./backend/stac-ingester)
- [`backend/stactools-hotosm/`](./backend/stactools-hotosm)
- [`backend/tilepack-api/`](./backend/tilepack-api)

Para desenvolvimento geral e pre-commit:

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

Consulte [`docs/dev/local-setup.md`](./docs/dev/local-setup.md) para a
arquitetura local, comandos `just`, portas e troubleshooting detalhado.

### Problemas comuns

- **Docker não inicia:** abra o Docker Desktop e confirme que o motor Linux
  está ativo; `docker info` deve devolver informações do servidor.
- **`env: 'bash\r': No such file or directory`:** atualize o checkout para
  incluir [`.gitattributes`](./.gitattributes) e reconstrua as imagens com
  `docker compose build --no-cache`.
- **Serviço ainda está a inicializar:** veja `docker compose ps` e aguarde os
  healthchecks; depois consulte `docker compose logs <serviço>`.
- **Frontend não abre em `localhost`:** use
  <http://imagery.localhost:8080>, que é o host configurado no proxy Nginx.
- **Falha de migration:** confirme que `uploader-db` está saudável e veja
  `docker compose logs uploader-migrations`.
- **Dados não aparecem no mapa:** execute `just test populate-prod`, aguarde a
  indexação e atualize a página.

### Limpeza e reinstalação

Para uma reinicialização completa do ambiente local, removendo bases de dados
e objetos armazenados:

```bash
docker compose down -v
docker compose up --build
```

Use este procedimento apenas quando não precisar preservar os dados locais.

## Direção do projeto

O GeoExpansão Luanda deverá apoiar:

- consulta e comparação de imagens multitemporais;
- seleção de áreas de interesse georreferenciadas;
- monitorização de novas construções;
- análise da ocupação do solo;
- identificação de áreas potencialmente vulneráveis.

## Origem e atribuição

Este projeto deriva do código aberto do [OpenAerialMap](https://github.com/hotosm/OpenAerialMap), distribuído pela [Humanitarian OpenStreetMap Team (HOTOSM)](https://www.hotosm.org/).

Consulte [LICENSE.md](./LICENSE.md) para os termos completos da licença GNU AGPL v3 e preserve os avisos de copyright ao redistribuir ou modificar o código.
