# SIM-13 — Implantação do Smart Industry Monitor na AWS EC2

## Objetivo, base e origem das evidências

Consolidar a implantação manual, a configuração e a operação do pipeline em
uma única EC2, incluindo validação com InterSCity falso, recuperação de falhas
e consultas ao middleware real do LSDi/UFMA. A implantação utilizou a `main`
no commit `c953b9329e8999431c06ee999d726e05fc1d74d9`, merge da PR #18 e
conclusão da [SIM-12](sim-12-escalabilidade.md).

Os resultados AWS deste documento foram fornecidos pela equipe como evidências
dos procedimentos executados manualmente. A consolidação documental não abriu
SSH, não acessou AWS/UFMA e não repetiu esses testes. Não foram fornecidos todos
os logs, snapshots e horários originais para inclusão no repositório; as tabelas
registram os resultados relatados, sem apresentar saídas reconstruídas como
logs reais. Os comandos abaixo são uma reprodução equivalente, conferida com
os arquivos do projeto, e não uma transcrição integral das sessões anteriores.

A apresentação acadêmica foi realizada com sucesso, conforme relato da equipe.
Não são atribuídas datas ou métricas adicionais aos eventos sem registro
fornecido. O kit temporário da SIM-13.7 não integra esta documentação versionada.

Referências: [fila durável](sim-09-fila-duravel.md),
[validação SIM-09](sim-09-validacao-final.md),
[containerização](sim-10-containerizacao.md),
[validação integrada local](sim-10.3-validacao-integrada.md),
[contrato SIM-11](sim-11-vibracao-rpm.md) e
[InterSCity falso](interscity-falso.md).

## Infraestrutura e configuração do servidor

Infraestrutura provisionada manualmente pelo console AWS:

| Configuração | Valor utilizado |
| --- | --- |
| Serviço / região | Amazon EC2 / us-east-2 (Ohio) |
| Sistema / arquitetura | Ubuntu Server 24.04 LTS / x86_64 |
| Instância | t3.small, 2 vCPUs e 2 GiB de RAM |
| Disco | EBS gp3, 20 GiB, criptografado |
| Docker Engine | 29.10.1 |
| Docker Compose | 5.8.1 |
| Docker Buildx | 0.39.1 |
| Git | 2.43.0 |

Foi utilizada uma instância, sem Kubernetes, Terraform, banco gerenciado,
balanceador, Nginx ou domínio personalizado. A escolha priorizou custo,
simplicidade e o escopo acadêmico. As versões acima são as observadas no
servidor; uma instalação futura dos pacotes atuais pode obter versões diferentes.

O Ubuntu foi atualizado e Docker Engine, Buildx e Compose foram instalados pelo
repositório oficial do Docker. Git, curl e jq foram instalados pelo APT.
Exemplo equivalente para um **servidor novo**, a executar por etapas:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl git jq
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<'EOF'
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: noble
Components: stable
Architectures: amd64
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
```

Abrir uma nova sessão SSH para aplicar o grupo. O grupo `docker` concede
privilégios equivalentes a root; limitar seus integrantes. A instalação foi
validada com `hello-world`:

```bash
docker run --rm hello-world
docker version
docker compose version
docker buildx version
git --version
systemctl is-active docker
systemctl is-enabled docker
```

O daemon recebeu rotação de logs em `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Em reprodução, integrar esses campos à configuração existente, sem sobrescrever
outras opções. Aplicar a configuração antes de criar os serviços; reiniciar
Docker em um host já ocupado exige uma janela de manutenção. Contêineres
existentes não passam a utilizar automaticamente novas opções de logging.

## Arquitetura implantada

```text
Dataset CSV histórico de 2024
  → dez processos Dataset Replayer em C
  → MQTT 3.1.1 / QoS 1 / Mosquitto
  → IoT Gateway em C: validação, mapeamento e preparação do payload
  → SQLite persistente: fila temporária + cursores
  → worker HTTP independente
  → InterSCity (real por HTTPS; falso pela rede Compose nos testes)
  → Backend REST em C, que consulta o InterSCity
  → Dashboard HTML/CSS/JS servido pelo próprio Backend
```

O Backend não consulta a fila SQLite do Gateway. O SQLite é um buffer durável
de entrega, não o repositório histórico definitivo de telemetrias. O falso
também utiliza SQLite para persistir seus dados de teste, em outro volume;
ele é uma ferramenta de validação, não substitui o middleware real na
arquitetura principal.

Há dez produtores independentes dentro do contêiner Replayer, gerenciados pelo
[launcher existente](../dataset-replayer/scripts/run-ten-machines.sh): CNC
1/2/3, Pump 6/7/8/9 e Compressor 11/12/13. Eles preservam valores e timestamps
do CSV; não geram amostras com o horário atual. O contrato tem dez propriedades
MQTT e seis capabilities InterSCity. `power` permanece null, sem capability.

Os componentes C são compilados pelos Makefiles existentes em imagens Arch;
o host Ubuntu não precisa fornecer suas bibliotecas de desenvolvimento.
As imagens podem ser reutilizadas, por ID/tag, em projetos Compose distintos.
Tags e pacotes não estão fixados por digest; registrar as imagens utilizadas
para reproduzir uma rodada, evitando rebuilds desnecessários na apresentação.

## Segurança e acesso remoto

- Security Group com SSH restrito ao IP autorizado; autenticação por chave.
- Desktop e notebook usaram chaves SSH independentes para administração.
- Nenhuma porta HTTP/HTTPS da aplicação foi aberta publicamente.
- Backend publicado somente no loopback da EC2.
- Mosquitto sem publicação de porta no ambiente falso/demonstração. No Compose
  base real, a porta 1883 é publicada apenas em `127.0.0.1`, não publicamente.
- InterSCity falso publicado somente em loopback; sem autenticação/TLS público.
- A saída HTTPS da EC2 para a UFMA é distinta de abrir HTTPS de entrada.

Exemplos genéricos, sem endereços ou chaves reais:

```bash
ssh -i ~/.ssh/chave.pem ubuntu@IP_PUBLICO_EC2
ssh -i ~/.ssh/chave.pem \
  -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:18080:127.0.0.1:8080 \
  ubuntu@IP_PUBLICO_EC2
```

Dashboard no computador do usuário: `http://localhost:18080`.
O túnel deve permanecer aberto. Depois de Stop/Start, conferir o IPv4 público
atual no console; ele pode mudar. Na validação relatada, a impressão digital
da chave SSH permaneceu igual apesar da mudança do endereço. Não ignorar uma
divergência de impressão digital sem verificá-la por canal administrativo.

## Ambientes independentes

| Ambiente | Projeto / arquivos | Destino do Gateway e Backend | Portas no loopback da EC2 |
| --- | --- | --- | --- |
| Validação falsa | `smart-industry-fake`; Compose base + fake | `http://interscity-fake:8000` | Backend 8080; falso 8000 |
| Integração real | `smart-industry-real`; apenas Compose base | `https://cidadesinteligentes.lsdi.ufma.br/interscity_lh` | Backend 8080; MQTT 1883 |
| Demonstração | Prefixo `smart-industry-demo-`; base + fake | `http://interscity-fake:8000` | Backend 8081; falso 8001 |

Cada projeto possui rede `<projeto>_default` e volume
`<projeto>_gateway_data`. Os ambientes falsos possuem também
`<projeto>_fake_interscity_data`. Esses namespaces isolam estado e tráfego;
usar as mesmas imagens não compartilha volumes. No ambiente de demonstração,
a latência artificial foi configurada em 60 ms e o túnel usou a porta local
18081 para o Backend remoto 8081.

Os Backends falso e real disputam a porta 8080 do host: não executá-los
simultaneamente nessa porta. O ambiente falso foi parado com contêineres e
volumes preservados antes da operação real; o ambiente de demonstração usa
8081/8001 para não interferir nos demais.

Nunca trocar o endpoint de um Gateway que possua pendências destinadas a outro
middleware. Mesmo um volume sem fila pode conter cursores de outro ambiente;
manter a identidade do projeto e do destino. Não editar cursores para forçar replay.

## Reprodução da implantação e comandos operacionais

### Código, configuração e build sequencial

Para reproduzir a base implantada em um clone novo:

```bash
git clone https://github.com/RenatoMuniz20/smart-industry-monitor.git \
  "$HOME/smart-industry-monitor"
cd "$HOME/smart-industry-monitor"
git checkout --detach c953b9329e8999431c06ee999d726e05fc1d74d9
git status --short
```

O CSV é rastreado no Git e montado somente leitura; não é preciso transferi-lo
separadamente. Dashboard e mapa também são bind mounts somente leitura.
Definir funções Bash para manter projeto, arquivos e destino explícitos:

```bash
fake_compose() {
  INTERSCITY_URL=http://interscity-fake:8000 \
    docker compose -p smart-industry-fake \
    -f docker-compose.yml -f docker-compose.fake.yml "$@"
}
real_compose() {
  INTERSCITY_URL=https://cidadesinteligentes.lsdi.ufma.br/interscity_lh \
    docker compose -p smart-industry-real -f docker-compose.yml "$@"
}
fake_compose --profile replay config
for service in gateway backend replayer interscity-fake; do
  fake_compose build "$service" || break
done
```

Conferir o sucesso de **todos** os builds antes de continuar. Na EC2, todas as
imagens foram construídas com sucesso. O build sequencial reduz concorrência
de instalação/compilação em 2 GiB. Os overrides `!reset`/`!override` requerem
Compose compatível; a versão utilizada foi 5.8.1. Não substituir as imagens
Arch por bibliotecas Ubuntu antigas sem nova validação do parser json-c.

### Pipeline falso e prontidão

```bash
fake_compose up -d --no-build --pull never --wait --wait-timeout 90 \
  mosquitto interscity-fake gateway backend
fake_compose ps
GATEWAY_ID=$(fake_compose ps -q gateway)
STARTED_AT=$(docker inspect --format '{{.State.StartedAt}}' "$GATEWAY_ID")
docker inspect --format '{{json .Config.Cmd}} {{json .Mounts}}' "$GATEWAY_ID"
docker logs --since "$STARTED_AT" "$GATEWAY_ID"
```

Exigir destino falso, volume correto e `Gateway pronto` na inicialização atual
antes de publicar. `running`, `service_started` e healthchecks de outros
serviços não comprovam SUBACK. Após queda MQTT, exigir assinatura renovada.
O `fake-stack.sh` procura prontidão em todo o histórico de logs; sua mensagem
isolada pode ser antiga. Conferir a sessão atual também ao utilizar o script.

Somente no falso, após essa barreira e em uma rodada com estado conhecido:

```bash
LIMIT=3 INTERVAL_MS=1000 fake_compose --profile replay up -d \
  --no-build --no-deps --pull never replayer
fake_compose wait replayer
fake_compose logs replayer
fake_compose logs --tail=50 gateway
curl -fsS --max-time 10 http://127.0.0.1:8000/__fake/stats | jq .
curl -fsS --max-time 10 http://127.0.0.1:8080/api/health
curl -fsS --max-time 20 http://127.0.0.1:8080/api/machines/latest | jq .
fake_compose exec -T gateway sqlite3 -readonly /data/telemetry.db \
  'PRAGMA integrity_check; PRAGMA journal_mode;
   SELECT status,count(*) FROM telemetry_queue GROUP BY status;
   SELECT machine_id,last_timestamp FROM delivered_cursor ORDER BY machine_id;'
```

O health do Backend indica que o REST está ativo, não que o middleware respondeu.
Conferir latest/histórico. Repetir as mesmas linhas com os mesmos cursores gera
duplicatas ignoradas, não novas entregas. Fila vazia sozinha não prova que um lote
foi recebido: confrontar PUBACKs, persistências, entregas, cursores e Collector.

Atalhos existentes, restritos ao projeto fixo de validação falsa:

```bash
scripts/fake-stack.sh up
LIMIT=3 INTERVAL_MS=1000 scripts/fake-stack.sh replay
scripts/fake-stack.sh stats
scripts/fake-stack.sh logs
```

`fake-stack.sh` força `smart-industry-fake` e a URL falsa. Não usá-lo para
selecionar o projeto real ou um projeto de demonstração por variável externa.
O `up` desse script também pode reconstruir imagens; as funções anteriores
permitem reutilizá-las sem build.

### Falha simulada, recriação e preservação

Os controles abaixo pertencem **somente ao falso**, não à instância UFMA:

```bash
curl -fsS --max-time 10 -X POST http://127.0.0.1:8000/__fake/down
# Com o lote inicial entregue, replay de seis linhas contém 30 repetições
# e 30 novas telemetrias. Não executar esse roteiro no ambiente real.
LIMIT=6 INTERVAL_MS=1000 fake_compose --profile replay up -d \
  --no-build --no-deps --pull never replayer
fake_compose wait replayer
fake_compose exec -T gateway sqlite3 -readonly /data/telemetry.db \
  'SELECT status,count(*) FROM telemetry_queue GROUP BY status;'
fake_compose stop gateway
fake_compose up -d --no-build --no-deps --pull never --force-recreate gateway
# Repetir inspeção do volume, prontidão atual, integridade e contagem da fila.
curl -fsS --max-time 10 -X POST http://127.0.0.1:8000/__fake/up
# Aguardar recuperação e confrontar fila, cursores, stats, latest e histórico.
```

Não iniciar outro replay para recuperar registros já persistidos. O worker usa
backoff de 1/2/4/8/16/30 s; a drenagem não é imediata após o restabelecimento.
Para parar preservando contêineres e volumes:

```bash
fake_compose --profile replay stop
```

`down` sem `-v` preserva volumes, mas remove contêineres/redes. Não usar
`wipe`, `down -v` ou reset do falso para reproduzir testes com dados preservados.
Gateway/Backend têm SIGTERM e 30 s de parada; Replayer tem 15 s e recolhe os
filhos. Não escalar o Gateway: apenas um worker deve consumir cada banco.

### Backend real e ambiente de demonstração

Com a porta 8080 livre, as imagens já construídas podem receber novas tags:

```bash
for service in backend gateway replayer; do
  docker image tag "smart-industry-fake-$service:latest" \
    "smart-industry-real-$service:latest"
done
real_compose config
real_compose up -d --no-build --no-deps --pull never backend
real_compose ps
```

Isso inicia somente o Backend. Não executar `real_compose up` sem nome de
serviço: o padrão também pode iniciar Gateway e enviar pendências. Uma
publicação real exige autorização e preflight separado, descrito adiante.

Exemplo equivalente de projeto novo para demonstração com falso e imagens
reutilizadas; não é registro de um novo ensaio executado nesta consolidação:

```bash
DEMO_PROJECT="smart-industry-demo-$(date -u +%Y%m%dT%H%M%S)"
for service in gateway backend replayer interscity-fake; do
  docker image tag "smart-industry-fake-$service:latest" \
    "$DEMO_PROJECT-$service:latest"
done
demo_compose() {
  INTERSCITY_URL=http://interscity-fake:8000 \
  FAKE_BACKEND_PORT=8081 FAKE_INTERSCITY_PORT=8001 \
  FAKE_LATENCY_MS=60 FAKE_JITTER_MS=0 FAKE_STORE_DELAY_MS=0 \
  FAKE_FAIL_RATE=0 FAKE_MAX_INFLIGHT=0 \
    docker compose -p "$DEMO_PROJECT" \
    -f docker-compose.yml -f docker-compose.fake.yml "$@"
}
demo_compose --profile replay config
demo_compose up -d --no-build --pull never --wait --wait-timeout 90 \
  mosquitto interscity-fake gateway backend
# Repetir a barreira de SUBACK atual antes de qualquer replay neste projeto.
```

O nome novo cria volumes independentes. Preservar esse nome ao retomar a mesma
rodada; criar outro projeto para uma rodada vazia, sem apagar a anterior.
Conferir IDs das imagens quando as tags tiverem sido atualizadas.
O túnel de demonstração usa:

```bash
ssh -i ~/.ssh/chave.pem -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:18081:127.0.0.1:8081 ubuntu@IP_PUBLICO_EC2
```

Dashboard: `http://localhost:18081`. Para operar, usar `demo_compose`, não o
script de projeto fixo. As verificações SQLite/REST anteriores se aplicam,
substituindo a função e as portas.

## Resultados observados na AWS, relatados pela equipe

### Validação inicial com o falso

| Verificação | Resultado informado |
| --- | --- |
| Produtores | Dez máquinas; três telemetrias por máquina |
| Publicação MQTT | 30 publicações confirmadas |
| Entrega e armazenamento | 30 telemetrias no falso; 177 medições no total |
| Estado final do Gateway | Fila vazia e dez cursores |
| Apresentação dos dados | Backend, dashboard e histórico funcionando |
| Observação de recursos após a validação | Cerca de 29 MiB somando o uso instantâneo dos quatro contêineres permanentes; cerca de 1,3 GiB de memória disponível e 14 GiB livres em disco na EC2 |

Uma telemetria contém várias medições por capability. O primeiro lote tem
177, não 180, porque valores ausentes não são enviados como capabilities.
A observação de recursos é uma fotografia após o teste, não um pico, medição
de build ou benchmark de capacidade máxima da t3.small.

### Indisponibilidade e recuperação automática

Após `__fake/down`, o Backend respondeu HTTP 502 nas consultas ao middleware.
O replay de seis amostras por máquina confirmou 60 publicações MQTT nessa
segunda rodada: 30 repetiam o lote anterior e foram ignoradas pela deduplicação;
30 novas telemetrias ficaram persistidas, com fila de 30 pendências e sem novos
dados armazenados pelo falso durante a falha.

O Gateway foi recriado usando o mesmo volume. As 30 pendências permaneceram,
`PRAGMA integrity_check` retornou `ok` e as retentativas usaram backoff
exponencial até 30 s. Após `__fake/up`, todas foram entregues automaticamente,
sem republicação MQTT para recuperá-las.

| Momento | Estado / quantidade informada |
| --- | --- |
| Após primeiro replay | 30 telemetrias únicas; 177 medições; fila vazia |
| Segundo replay durante a falha | 60 PUBACKs nessa rodada; 30 duplicatas e 30 novas pendências |
| Após recriar Gateway, ainda indisponível | 30 pendências preservadas; integridade ok |
| Após restabelecer o falso | 60 telemetrias únicas acumuladas; 355 medições acumuladas; fila vazia; dez cursores atualizados |

As duas rodadas somam 90 publicações MQTT confirmadas, mas apenas 60 telemetrias
únicas entregues. O segundo lote acrescentou 178 medições: 177 + 178 = 355.
Não confundir esses números com mensagens MQTT adicionais nem com a seleção
ainda não publicada no ambiente real. Backend e dashboard voltaram a operar.
Não houve perda observada nesse cenário; isso não estabelece exactly-once.

### Stop/Start da EC2

Foi realizado Stop/Start completo pelo console, não somente reinício de um
contêiner. Segundo a equipe, houve mudança do `boot_id` Linux e do IPv4 público,
com preservação da impressão digital SSH. Docker permaneceu ativo e habilitado;
os quatro serviços permanentes retornaram e o Replayer continuou encerrado.
O Gateway voltou a assinar MQTT.

Foram preservadas 355 medições, fila vazia e dez cursores. O JSON da API REST
e os cursores eram idênticos antes/depois; integridade SQLite retornou `ok`.
O histórico visual foi conferido novamente no dashboard. Os valores brutos
do boot_id, endereços e snapshots não são reproduzidos sem os arquivos originais.

Volumes Docker no EBS preservam dados fora da camada gravável do contêiner.
O disco foi mantido no Stop/Start. `restart: unless-stopped` explica o retorno
dos serviços anteriormente ativos quando Docker voltou; não implica reativar
serviços explicitamente parados pelo operador. O Replayer usa `restart: "no"`.
Essa proteção não substitui backup nem garante retenção após exclusão do volume
EBS/terminação da instância conforme sua configuração.

## Integração real e publicação controlada

Foram confirmados pela equipe, em consultas reais a partir da EC2:

- HTTPS com `https://cidadesinteligentes.lsdi.ufma.br/interscity_lh`.
- Resource Catalog e Data Collector acessíveis; dez recursos previamente
  cadastrados e telemetrias históricas das SIMs anteriores encontrados.
- Capabilities `sim_vibration_rms` (ID 50) e `sim_rpm` (ID 51) existentes.
- Backend real healthy, API com dez máquinas e dashboard com dados da UFMA.
- Vibração e RPM como null nas respostas consultadas, pois ainda não continham
  medições dessas capabilities. Isso não significa inexistência no catálogo.

Não foram criados recursos ou capabilities nesta etapa. Backend healthy não
comprova sozinho integração: as consultas reais relatadas são evidências
separadas. A consolidação documental não repetiu nenhuma delas.

### SIM-13.7 — situação dos blocos operacionais

Foi preparado um kit Bash/Python temporário, fora do repositório, com aprovação
separada entre blocos. Seu estado segundo as evidências fornecidas:

| Bloco | Escopo | Situação documentada |
| --- | --- | --- |
| A | Consulta atualizada, seleção, expectativas, override, imagens, criação sem iniciar e preflight SQLite | Executado com sucesso na EC2 |
| B | Iniciar Mosquitto/Gateway e confirmar assinatura atual | Planejado; execução sem confirmação |
| C | Iniciar uma única vez o Replayer inspecionado | Planejado; execução sem confirmação |
| D | Conferir fila, cursores, HTTP e conteúdo/multiplicidade no Collector | Planejado; execução sem confirmação |

O Bloco A selecionou três registros inéditos por máquina: 30 telemetrias e
**178 medições esperadas**, com 28 de RPM e 30 de cada uma das outras cinco
capabilities. Gerou CSV temporário sem alterar o original e override do bind
no mesmo destino `/app/data/predictive_maintenance_v3.csv`, somente leitura.
As imagens foram reutilizadas; Gateway, Mosquitto e Replayer foram criados,
mas não iniciados. O volume real foi conferido independente, sem pendências
nem cursores, por inspeção offline sem rede e somente leitura. O Backend real
permaneceu operacional. O Bloco A não publicou telemetrias.

O preparo usou `docker compose create --no-build --pull never gateway` e
`docker compose up --no-start --no-build --no-deps --pull never replayer`,
conforme o procedimento final fornecido. `create` não tem opção `--no-deps`
e não inicia serviços; pode criar dependências. O estado efetivo do produtor
precisa ser inspecionado antes de qualquer comando separado de início.

Uma continuação autorizada exige consulta atualizada ao Collector imediatamente
antes de publicar, usando o maior timestamp entre todas as capabilities de cada
recurso. Se os timestamps avançarem ou houver outro publicador, parar e revisar
a seleção. Não repetir cegamente um lote após timeout. Preservar banco, logs e
resultado ambíguo para diagnóstico/reconciliação.

A validação planejada compara as respostas brutas individuais de
`POST /collector/resources/{uuid}/data` com `expected.json`, por UUID,
capability, timestamp UTC, valor e multiplicidade. Deve informar esperadas,
encontradas, ausentes, divergentes e duplicadas. A API do Backend deduplica
histórico e não é suficiente para detectar duplicações no middleware.

**As 178 medições não são apresentadas como armazenadas na UFMA.** Não há
comprovação fornecida da nova publicação, dos resultados B/C/D ou de vibração/RPM
preenchidos após esse lote. O kit não é versionado nem substituído por um novo
script nesta entrega documental.

## Demonstração acadêmica e relação com a SIM-12

A apresentação foi realizada com sucesso. Foi preparado um projeto exclusivo
na AWS para mostrar SSH, Docker, dashboard pelo túnel, replay, histórico,
aumento da frequência, fila SQLite, falha do falso, recriação do Gateway e
recuperação automática. Não se inferem resultados individuais adicionais
somente do sucesso da apresentação.

O roteiro proposto previa lotes acumulados de 100, 600 e 650 telemetrias.
Não há evidências adicionais fornecidas para registrar essas contagens como
efetivamente atingidas durante a apresentação. Elas permanecem planejamento,
não resultados medidos.

Os três cenários de 600 telemetrias, intervalos de 1000/500/200 ms e métricas
de recursos da [SIM-12](sim-12-escalabilidade.md) foram executados **localmente**.
Não são benchmarks da EC2 nem da capacidade máxima da instância real da UFMA.

## Limitações, TAP e conclusão

- Backend sem autenticação própria; acesso remoto restrito ao túnel SSH.
- IPv4 público dinâmico e uma única EC2, sem alta disponibilidade da infraestrutura.
- Replayer finito, com dados históricos de 2024 e cursores que ignoram amostras
  com timestamp menor/igual ao confirmado; não atende entrega fora de ordem.
- SQLite como fila temporária; pendências/blocked e logs exigem acompanhamento
  de disco. Não existe limite de capacidade configurável da fila.
- PUBACK MQTT não é COMMIT SQLite nem persistência no middleware; sessão MQTT
  limpa pode perder publicações enquanto Gateway/broker estiverem indisponíveis.
- Não há exactly-once. HTTP 201 do Adaptor real não comprova armazenamento
  no Data Collector; respostas ambíguas e consistência eventual podem duplicar.
- A reconciliação de entregas ambíguas neste commit ainda consulta apenas as
  quatro capabilities originais. Exigir conferência das seis diretamente
  no Collector, inclusive depois de uma recuperação por timestamp.
- O falso valida mecanismos e serve de contingência à apresentação; não
  substitui o InterSCity real na arquitetura principal. Seus testes de carga
  e falhas não comprovam capacidade máxima ou comportamento integral da UFMA.
- Tags de imagens/pacotes são móveis; preservar identificação das imagens e
  evidências, além dos volumes e do EBS. Não publicar dados reais sem autorização.

O TAP original não foi localizado entre os documentos deste repositório.
A restrição informada de não manter banco próprio precisa ser lida com a
[proposta de exceção da SIM-09](sim-09-validacao-final.md): SQLite apenas como
fila de entrega, não como substituto do InterSCity. A aprovação formal dessa
exceção continua com a equipe; não se presume aprovação nem se altera o TAP.
O falso é instrumento de teste, e as dez máquinas continuam processos
independentes, sem novos serviços de produção ou mudança arquitetural.

As evidências relatadas sustentam o encerramento da implantação e validação
operacional com o falso: entrega, deduplicação, persistência, recriação,
recuperação e Stop/Start da EC2, além de consultas reais e uso do dashboard.
O encerramento documental da SIM-13 fica sujeito à revisão da equipe e **não**
declara concluída a publicação controlada real: B/C/D da SIM-13.7 permanecem
sem confirmação. Nenhuma nova implementação ou operação remota foi realizada
para produzir este documento.
