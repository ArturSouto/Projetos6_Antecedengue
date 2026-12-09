# AnteceDengue - Projeto 6 (G15)

Projeto 6 da CESAR School (2026.2). Aqui estão juntos os dois trabalhos do AnteceDengue:

- **[AnteceDengue/](AnteceDengue/)**, parte de Machine Learning: prevê o risco de dengue (baixo, médio ou alto) da semana seguinte em cada um dos 94 bairros do Recife. Usa RandomForest, MLflow, Airflow, MQTT, Postgres, uma API em FastAPI e um dashboard em Streamlit.
- **[Embarcados_AnteceDengue/](Embarcados_AnteceDengue/)**, parte de Sistemas Embarcados: estação com ESP32 e FreeRTOS que mede temperatura, umidade e chuva, acende um semáforo de risco e manda os dados por MQTT (IPv6) para um painel em tempo real, com alertas no celular.

A primeira tela é o dashboard do AnteceDengue. Logo abaixo do cabeçalho tem o botão "Ir para o painel da estação IoT (Sistemas Embarcados)", que abre o painel da estação em outra aba. No painel do Embarcados, o botão "Voltar ao AnteceDengue (ML)" traz de volta para o dashboard. O login do dashboard fica lembrado por 8 horas, então dá para ir e voltar sem digitar a senha de novo.

```
Parte de ML (é o que alimenta o pipeline e o modelo)
  estação simulada (Open-Meteo) --MQTT antecedengue/estacoes/<id>/leituras--> Mosquitto
      --> ingestor --> Postgres --> API --> dashboard (8501)

Parte de Embarcados (só o painel da estação)
  ESP32 --MQTT antecedengue/v1/<id>/telemetry--> Mosquitto
      --> servidor do Embarcados (SQLite) --> painel (8010)

dashboard (8501) <---- botões de ida e volta ----> painel (8010)
```

As duas partes usam o mesmo Mosquitto, mas o ingestor do ML só assina `antecedengue/estacoes/+/leituras`. As leituras do ESP32 (`antecedengue/v1/<id>/telemetry`) não entram no Postgres do ML nem no modelo; isso foi decisão do professor de ML. O modelo é alimentado pela estação simulada com dados da Open-Meteo. As duas telas só se ligam pelos botões.

### De onde vem cada pasta

- `AnteceDengue/` é uma cópia do repositório de ML tirada em 08/12/2026 (commit `0cb99fb`). O repositório oficial, que continua sendo atualizado, é https://github.com/caiofoonseca/AnteceDengue. Nesta cópia foram acrescentados só o botão para o Embarcados, o login lembrado por 8 horas e nomes próprios para as imagens Docker.
- `Embarcados_AnteceDengue/` é uma cópia do repositório do Erick, https://github.com/7RICK0/Embarcados_AnteceDengue (commit `58222f8`), onde está todo o histórico de desenvolvimento do embarcados. Nesta cópia foi acrescentado só o botão de voltar ao dashboard.

## Como rodar

Precisa do Docker Desktop aberto (com "Engine running" no rodapé), de uns 5 GB livres em disco, de Git e de Python instalado (só para gerar o `.env`). Os comandos abaixo são para o PowerShell do Windows e rodam na pasta do projeto.

0. Baixar o projeto:
   ```powershell
   git clone https://github.com/ArturSouto/Projetos6_Antecedengue.git
   cd Projetos6_Antecedengue
   ```

1. Gerar o `.env` com as senhas (só na primeira vez). Ele fica fora do git.
   ```powershell
   python AnteceDengue/scripts/setup_env.py
   ```

2. Subir os serviços. Para testar, use a versão sem o Airflow, que é bem mais leve:
   ```powershell
   docker compose up -d --build mosquitto postgres mlflow seed-mlflow ingestor sensor-sim sensor-agg api dashboard embarcados
   ```
   Para a apresentação, suba tudo, com o Airflow (precisa de uns 8 a 10 GB livres):
   ```powershell
   docker compose up -d --build
   ```
   O `--build` só é necessário na primeira vez ou depois de mexer no código. Nas outras vezes use `--no-build`, que sobe em poucos segundos.

3. Abrir http://localhost:8501 e entrar com o usuário `g15`. A senha é o valor de `DASHBOARD_PASSWORD` no `AnteceDengue/.env` (cada pessoa que roda o `setup_env.py` ganha uma senha diferente). O login vale por 8 horas nesse navegador; o botão "Sair" encerra antes disso.

4. Desligar quando terminar:
   ```powershell
   docker compose stop
   ```
   Isso só desliga os serviços, nada é apagado. Para liberar também a memória do Docker, feche o Docker Desktop (ou rode `docker desktop stop`).

   Para religar, abra o Docker Desktop, espere o "Engine running" e rode, na pasta `Projetos6_Antecedengue`:
   ```powershell
   docker compose up -d --no-build mosquitto postgres mlflow seed-mlflow ingestor sensor-sim sensor-agg api dashboard embarcados
   ```

### Endereços

| Endereço | O que é |
|---|---|
| http://localhost:8501 | Dashboard do AnteceDengue (mapa, ranking, bairro, projeção 2026, sensor e modelo) |
| http://localhost:8010 | Painel da estação do Embarcados |
| http://localhost:8000/docs | Documentação da API |
| http://localhost:5000 | MLflow |
| http://localhost:8080 | Airflow (só subindo tudo; o login está em `AIRFLOW_ADMIN_USER` e `AIRFLOW_ADMIN_PASSWORD` no `.env`) |

## Sem a placa

O painel do Embarcados abre normalmente sem a placa, mostrando "Aguardando dados" e "Estação offline". Para ver dados chegando, dá para usar o simulador de estação do projeto do Embarcados (precisa do `paho-mqtt`):

```powershell
python Embarcados_AnteceDengue/applications/tools/simulate_station.py --station rec02 --interval 3
```

## Com a placa (ESP32)

A placa encontra o servidor por um aviso enviado na rede local, e esse aviso não sai de dentro do Docker. Por isso, na demonstração com a placa, o painel do Embarcados roda direto no PC e o resto continua no Docker:

```powershell
docker compose stop embarcados
cd Embarcados_AnteceDengue/applications/backend
pip install -r requirements.txt
$env:PORT = "8010"; $env:MQTT_HOST = "localhost"; python main.py
```

Placa, PC e celular precisam estar na mesma rede Wi-Fi de 2,4 GHz. Rede com página de login (como o Wi-Fi da faculdade costuma ser) não funciona com o ESP32; nesse caso use o roteador do celular. Se a rede mudar, o nome e a senha precisam ser trocados no `secrets.h` e o firmware gravado de novo. Como gravar o firmware e configurar o Wi-Fi e os alertas está no [README do Embarcados](Embarcados_AnteceDengue/README.md).

## Problemas que já aconteceram

- **O Docker travou ou deu "input/output error" no build:** foi falta de espaço em disco. `docker builder prune -af` apaga o que sobrou dos builds. Também vale colocar um limite em Settings > Resources > Advanced > Disk usage limit no Docker Desktop (15 GB, por exemplo).
- **PC lento com o Docker ligado:** os serviços usam por volta de 1,2 GB de RAM. Se faltar memória, o Windows começa a usar o disco (`pagefile.sys`). Use a versão sem o Airflow e rode `docker compose stop` ao terminar.
- **"Não consegui falar com a API" no dashboard:** a API demora uns 30 segundos para subir. Espere e recarregue a página. `docker compose ps` mostra como está cada serviço.
- **O botão "Voltar ao AnteceDengue (ML)" não aparece no painel do Embarcados:** o navegador está mostrando a versão antiga guardada. Aperte Ctrl+F5 na página.
- **Porta ocupada:** as portas do AnteceDengue podem ser trocadas no `AnteceDengue/.env` (`API_HOST_PORT`, `DASHBOARD_HOST_PORT`, `AIRFLOW_HOST_PORT`...). O painel do Embarcados tem que continuar na 8010, porque é esse o endereço que o botão do dashboard abre.

## Estrutura

```
Projetos6_Antecedengue/
├── docker-compose.yml          sobe as duas partes juntas
├── AnteceDengue/               Machine Learning e MLOps
│   ├── app/                    dashboard Streamlit (onde fica o botão para o Embarcados)
│   ├── api/                    API FastAPI
│   ├── src/                    dados, features, treino e inferência
│   ├── dags/                   DAGs do Airflow
│   ├── notebooks/              EDA
│   ├── models/, reports/       modelo final, métricas e figuras
│   └── docker-compose.yml
└── Embarcados_AnteceDengue/    Sistemas Embarcados
    ├── esp32-esp8266/          firmware do ESP32 (FreeRTOS, PlatformIO, Wokwi)
    ├── applications/           servidor FastAPI + SQLite e painel web
    ├── schematics/             circuito e ligações
    └── docs/                   relatório, protocolo MQTT e evidências
```

Cada parte tem o próprio README, com os detalhes:
- [AnteceDengue/README.md](AnteceDengue/README.md): dados, modelo, experimentos, API e Airflow
- [Embarcados_AnteceDengue/README.md](Embarcados_AnteceDengue/README.md): hardware, firmware, IPv6 e alertas

## Testes

```powershell
cd AnteceDengue; pytest
```
```powershell
cd Embarcados_AnteceDengue/applications/backend; pytest -q
```

## Equipe

| Nome | GitHub |
|---|---|
| Artur Souto Maior | [ArturSouto](https://github.com/ArturSouto) |
| Caio Fonseca | [caiofoonseca](https://github.com/caiofoonseca) |
| Eduardo Roma | [Duduroma](https://github.com/Duduroma) |
| Erick Belo | [7RICK0](https://github.com/7RICK0) |
| Guilherme Alencar | [GuilhermeAlencar22](https://github.com/GuilhermeAlencar22) |
| Lui Manso | [luivazmanso7](https://github.com/luivazmanso7) |
| Rodrigo Leal | [Rodrigo1m](https://github.com/Rodrigo1m) |

Site do projeto: https://sites.google.com/cesar.school/g15antecedengue?usp=sharing

## Licença

O código está sob a licença MIT ([LICENSE](LICENSE)), a mesma do repositório de ML. O código do embarcados veio do repositório do Erick, https://github.com/7RICK0/Embarcados_AnteceDengue, onde está o histórico de commits dessa parte. O histórico da parte de ML está em https://github.com/caiofoonseca/AnteceDengue.

Dados de casos: Portal de Dados Abertos do Recife (ODbL). Clima: InfoDengue e [Open-Meteo.com](https://open-meteo.com/) (uso não comercial). O índice de risco serve para ordenar os bairros, não é probabilidade de surto nem diagnóstico.
