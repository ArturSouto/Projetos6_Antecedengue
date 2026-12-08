# Projetos6_Antecedengue

Repositório do Projeto 6 (G15, CESAR School) que junta os dois trabalhos do AnteceDengue:

| Pasta | O que é | Tela |
|---|---|---|
| [`AnteceDengue/`](AnteceDengue/) | Machine Learning e MLOps: modelo de risco de dengue por bairro, MLflow, Airflow, MQTT, Postgres, API FastAPI e dashboard Streamlit | **Tela principal** (abre primeiro), http://localhost:8501 |
| [`Embarcados_AnteceDengue/`](Embarcados_AnteceDengue/) | Sistemas Embarcados: estação ESP32 com FreeRTOS, semáforo de risco, MQTT/IPv6, servidor FastAPI + SQLite e painel em tempo real | Painel da estação, http://localhost:8010 |

O código das duas pastas é o original de cada projeto. A única mudança é um botão no cabeçalho do dashboard do
AnteceDengue, **"Ir para o painel da estação IoT (Sistemas Embarcados)"**, que abre o painel do Embarcados em outra aba.
O endereço vem da variável `EMBARCADOS_URL` (padrão `http://localhost:8010`).

## Subir tudo com um comando
1. Crie `AnteceDengue/.env` a partir de `AnteceDengue/.env.example` (ou rode `python AnteceDengue/scripts/setup_env.py`).
2. Na raiz deste repositório:
   ```bash
   docker compose up --build -d
   ```
   O `docker-compose.yml` da raiz inclui o compose do AnteceDengue e acrescenta o serviço `embarcados` (servidor e
   painel da estação), ligado ao mesmo Mosquitto. Os tópicos não se misturam: o AnteceDengue usa
   `antecedengue/estacoes/...` e o Embarcados usa `antecedengue/v1/...`.
3. Abra http://localhost:8501 (dashboard do AnteceDengue) e use o botão para ir ao painel da estação.

| Serviço | Porta |
|---|---|
| Dashboard AnteceDengue (Streamlit) | 8501 |
| API AnteceDengue (FastAPI) | 8000 |
| Painel e servidor do Embarcados | 8010 (`EMBARCADOS_HOST_PORT`) |
| Mosquitto (compartilhado) | 1883 |
| MLflow / Airflow | 5000 / 8080 |

## Com a placa física (ESP32)
A placa acha o servidor por um aviso UDP na rede local, que não sai de dentro do Docker. Para a demonstração com a
placa, rode o servidor do Embarcados direto no PC, na porta 8010, usando o Mosquitto do compose:

```powershell
cd Embarcados_AnteceDengue/applications/backend
pip install -r requirements.txt
$env:PORT = "8010"; $env:MQTT_HOST = "localhost"; python main.py
```

Nesse caso suba o compose sem o serviço `embarcados` (`docker compose up -d` e depois `docker compose stop embarcados`).
O passo a passo do firmware e dos alertas está em [`Embarcados_AnteceDengue/README.md`](Embarcados_AnteceDengue/README.md).
O `iniciar.bat` original do Embarcados continua funcionando sozinho, mas usa a porta 8000, a mesma da API do AnteceDengue.

## Documentação de cada projeto
- AnteceDengue (ML): [`AnteceDengue/README.md`](AnteceDengue/README.md)
- Embarcados: [`Embarcados_AnteceDengue/README.md`](Embarcados_AnteceDengue/README.md)
