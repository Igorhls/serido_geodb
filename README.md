# GeoBDG — BDG Seridó Renovável

Repositório oficial do projeto de pesquisa: **Estudo da construção de um banco de dados geoespacial de energia renovável: vetorização e mapeamento aplicado na Região do Seridó Potiguar.**

Projeto vinculado ao **Edital nº 19/2025 - PROPI/RE/IFRN - PIBIC-Af/CNPq**.

🌐 **Portal em Produção:** [https://bdgserido.duckdns.org](https://bdgserido.duckdns.org)

---

## 🎯 Objetivo

Este projeto constrói e mantém um banco de dados geoespacial vetorial sobre empreendimentos de energia eólica e solar na Região do Seridó Potiguar (RN), com projeção oficial **SIRGAS 2000 / UTM Zona 24S (`EPSG:31984`)**.

A plataforma organiza e disponibiliza gratuitamente dados atualizados, padronizados e prontos para uso em SIG (QGIS) para pesquisadores, gestores públicos e a comunidade acadêmica, apoiando o planejamento energético e ambiental na região.

---

## 🚀 Funcionalidades do WebGIS

1. **Portal Inicial (`/mapas/`)**:
   - Identidade visual própria (**GeoBDG**) com logo vetorial animada (`favicon.svg`) e textos institucionais e científicos consolidados.
   - Mapa interativo simplificado do Rio Grande do Norte (RN) gerado em tempo real a partir do cruzamento espacial entre a malha municipal e a base de dados PostGIS.
   - **Destaque do Seridó**: delimitação visual da microrregião do Seridó com bordas tracejadas laranja, preservando a interatividade por município.
   - **Painel de Estatísticas**: contagem dinâmica de torres cadastradas (`289` torres distribuídas em `7` municípios atualmente) e data da última atualização (`atualizado_em`).

2. **Mapa WebGIS Interativo (`/mapas/mapa/`)**:
   - Visualização espacial completa com **Leaflet** e **Leaflet.markercluster**, alternando entre visão agrupada e individual.
   - **Camadas Base**: OpenStreetMap via servidor `osmfr` (`tile.openstreetmap.fr/osmfr`, evitando bloqueios HTTP 403 do servidor principal do OSM) e imagem de Satélite (Esri World Imagery).
   - **Marcadores Vetoriais SVG**: ícones vetoriais detalhados para aerogeradores com popups contendo Parque Eólico, Município, Situação Operacional, Coordenadas (Lat/Lon) e Fonte.
   - **Painel Flutuante Dark Mode**: total de torres e timestamp de última sincronização.

3. **Central de Downloads de Shapefiles (`/mapas/downloads/`)**:
   - Página pública dedicada ao download dos pacotes vetoriais (`.zip` contendo `.shp`, `.shx`, `.dbf` e `.prj` em `SIRGAS 2000 / UTM 24S`).
   - Disponibiliza tanto a **base consolidada de todos os municípios** (`torres_00_todos_os_municipios.zip`) quanto recortes individuais por município (`Bodó`, `Cerro Corá`, `Currais Novos`, `Lagoa Nova`, `Parelhas`, `São Vicente` e `Tenente Laurentino Cruz`).
   - Geração automatizada via comando customizado do Django (`python manage.py gerar_shapefiles`) utilizando `pyshp`, além de action dedicada no Django Admin.

4. **Importação Automatizada via Shapefile (`/mapas/upload/`)**:
   - Área administrativa para envio de Shapefiles compactados (`.zip`) com suporte a **Arrastar e Soltar (Drag & Drop)**.
   - **Cruzamento Espacial Automático**: identifica e grava automaticamente o município do RN correspondente a cada ponto importado.
   - **Mapeamento de Atributos**: importa automaticamente colunas de Status (`STATUS`, `status_operacional`, `Situação`) e Fonte (`FONTE`, `fonte_dado`, `Fonte`) provenientes do QGIS.

5. **Painel Django Admin (`/admin/`)**:
   - Gestão completa dos modelos `EmpreendimentoEolico` (pontos) e `EmpreendimentoSolar` (polígonos), com busca, filtros por município/parque, visualização no mapa administrativo e ação para regerar os pacotes Shapefile.

---

## 📈 Status do Projeto

* **Modelagem & Banco de Dados Espacial (PostGIS / EPSG:31984):** Concluído.
* **Desenvolvimento do WebGIS (Leaflet + Identidade GeoBDG):** Concluído.
* **Importação Drag-and-Drop de Shapefile & Cruzamento Municipal:** Concluído.
* **Central de Downloads de Shapefiles & API GeoJSON:** Concluído.
* **Publicação em Produção (HTTPS + Otimização de Performance):** Concluído ([https://bdgserido.duckdns.org](https://bdgserido.duckdns.org)).
* **Ampliação da Base de Dados (Eólica & Solar):** Em Andamento Contínuo.

---

## 💻 Tecnologias Utilizadas

- **Backend:** Python 3.14, Django 5+/6+ & GeoDjango
- **Banco de Dados:** PostgreSQL 18 + PostGIS (`CONN_MAX_AGE=60` em produção)
- **Servidor em Produção:** Gunicorn + PM2 + Nginx (HTTPS/SSL Let's Encrypt)
- **Frontend:** HTML5, CSS3, JavaScript, Leaflet & Leaflet.markercluster
- **Bibliotecas & Ferramentas Espaciais:** GDAL/OGR, PROJ, GEOS, `pyshp` (`3.1.4`) e Turf.js

---

## ⚙️ Configuração & Execução

### 1. Executando Localmente com Docker Compose
1. Crie o arquivo `PostGIS/.env` com `POSTGRES_USER` e `POSTGRES_PASSWORD`.
2. Inicialize os containers:
   ```bash
   cd PostGIS
   docker compose up -d
   ```
3. Acesse localmente:
   - **Portal WebGIS:** `http://localhost:8000/` (redireciona para `/mapas/`)
   - **Mapa Interativo:** `http://localhost:8000/mapas/mapa/`
   - **Central de Downloads:** `http://localhost:8000/mapas/downloads/`
   - **Painel Admin:** `http://localhost:8000/admin/`

### 2. Variáveis de Ambiente em Produção (`WEBGIS/.env`)
O arquivo `WEBGIS/meu_site/settings.py` carrega automaticamente um arquivo `WEBGIS/.env` (ignorado pelo `.gitignore`), mantendo credenciais fora do repositório:

```env
DEBUG=False
SECRET_KEY=sua-chave-secreta
ALLOWED_HOSTS=localhost,127.0.0.1,bdgserido.duckdns.org
CSRF_TRUSTED_ORIGINS=https://bdgserido.duckdns.org

DB_ENGINE=django.contrib.gis.db.backends.postgis
DB_NAME=bdg_db
DB_USER=bdg_user
DB_PASSWORD=sua-senha-do-banco
DB_HOST=127.0.0.1
DB_PORT=5432
DB_CONN_MAX_AGE=60
```

### 3. Regerando Pacotes Shapefile para Download
Sempre que houver novas importações no banco, regenere os arquivos `.zip` de `/mapas/downloads/` com:
```bash
cd WEBGIS
python manage.py gerar_shapefiles
```

---

## 💾 Backup do Banco de Dados

Para gerar um dump compactado (`.dump`) no ambiente Docker:
```bash
cd PostGIS
./backup_db.sh
```
Os arquivos são salvos em `PostGIS/backups/`.

---

## 🌐 API de Dados Espaciais (WebGIS -> QGIS)

O portal expõe um endpoint REST que consulta os dados ao vivo no PostGIS e os entrega em formato **GeoJSON** nativo, permitindo conexão direta no QGIS sem precisar expor a porta do banco de dados.

### 📌 Endpoint Principal
* **URL de Produção:** `https://bdgserido.duckdns.org/mapas/api/eolicas/`
* **URL Local:** `http://localhost:8000/mapas/api/eolicas/`
* **Método HTTP:** `GET`
* **Formato de Saída:** `application/json` (GeoJSON)

### 🗺️ Como Consumir a API no QGIS
1. Abra o **QGIS**.
2. Acesse **Camada** -> **Adicionar Camada** -> **Adicionar Camada Vetorial...** (`Ctrl + Shift + V`).
3. Em **Tipo de fonte**, selecione **Protocolo: HTTP(S), cloud, etc.**
4. Em **URI**, cole:
   ```text
   https://bdgserido.duckdns.org/mapas/api/eolicas/
   ```
5. Clique em **Adicionar** para carregar a camada de aerogeradores diretamente no projeto.

---

## 🧑‍💻 Equipe

* **Pesquisadores (Bolsistas):** Maria Luiza e Igor Henrique
* **Orientador:** Flánelson Monteiro
* **Grupo de Pesquisa:** Processamento Mineral
* **Instituição:** Instituto Federal de Educação, Ciência e Tecnologia do Rio Grande do Norte (IFRN)
