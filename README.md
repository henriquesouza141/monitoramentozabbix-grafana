# Zabbix 8 e Grafana com Docker Compose

Ambiente de monitoramento com Zabbix Server, interface web Nginx, agente Linux, MySQL e Grafana. O Zabbix coleta e armazena as métricas; o Grafana consulta a API do Zabbix para montar painéis.

Esta configuração utiliza uma única instância de cada serviço. Não implementa alta disponibilidade, HTTPS, alertas ou dashboards personalizados automaticamente.

## Componentes

| Serviço no Compose | Imagem / versão | Função |
| --- | --- | --- |
| `mysql` | `mysql:8.4.13.1` | Banco de dados do Zabbix |
| `zabbix-server` | `zabbix/zabbix-server-mysql:alpine-8.0.0` | Coleta, processamento e avaliação de alertas |
| `zabbix-agent` | `zabbix/zabbix-agent:alpine-8.0.0` | Coleta de informações do container Linux |
| `zabbix-nginx` | `zabbix/zabbix-web-nginx-mysql:alpine-8.0.0` | Interface web e API do Zabbix |
| `zabbix-grafana` | `grafana/grafana:13.3.2` | Visualização das métricas |

O Grafana instala o plugin `alexanderzobnin-zabbix-app` na versão `6.12.0` antes de carregar o provisionamento. A instalação do plugin precisa de acesso à internet quando ele ainda não estiver disponível no volume.

```text
Agentes / proxies / senders --> Zabbix Server:10051 --> MySQL:3306
                                    |
                            Agente local:10050

Navegador --> Zabbix Web:8080 --> Zabbix Server / MySQL
Navegador --> Grafana:3000 --> Zabbix Web / API
```

Dentro da rede Docker, os serviços se comunicam pelos nomes definidos no Compose, sem IPs fixos. As portas internas do desenho não são todas publicadas no host.

## Requisitos

- Docker Engine ou Docker Desktop em execução, usando **containers Linux**.
- Docker Compose v2 atualizado; adote a versão `2.24.0` ou superior como base.
- Acesso aos registros de imagens e ao catálogo de plugins do Grafana.
- Espaço em disco para imagens, histórico do Zabbix e backups. Dimensione CPU, memória e retenção conforme a quantidade de itens e a frequência de coleta.
- No Windows, os comandos abaixo usam PowerShell. Execute-os na pasta deste projeto.

Confira as ferramentas:

```powershell
docker version
docker compose version
```

## Antes de começar: ambiente novo ou existente

**Os passos de instalação abaixo pressupõem volumes novos.** Se já houver dados, siga a seção de atualização e faça backup antes de iniciar o Compose modificado.

Os volumes têm nomes fixos `mysql` e `grafana`, preservados da configuração anterior. Verifique se pertencem a esta instalação:

```powershell
docker volume ls
docker volume inspect mysql grafana
```

Em uma instalação nova, é normal que o segundo comando informe que os volumes ainda não existem. Como os nomes são globais no Docker, outra cópia deste projeto no mesmo daemon pode compartilhar esses dados e conflitar com os nomes dos containers.

## 1. Preparar o arquivo de ambiente

Se ainda não houver `.env`, copie o exemplo:

```powershell
if (-not (Test-Path -LiteralPath .env)) {
    Copy-Item -LiteralPath .env-exemplo -Destination .env
}
notepad .env
```

Preencha `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD` e `GRAFANA_ADMIN_PASSWORD` com senhas fortes e diferentes. O Compose recusa a inicialização se alguma delas estiver vazia. Use aspas simples ao redor de valores que contenham `$`, `#` ou espaços.

| Variável | Valor inicial / padrão | Uso |
| --- | --- | --- |
| `MYSQL_ROOT_PASSWORD` | Obrigatória, sem valor no exemplo | Administração do MySQL |
| `MYSQL_PASSWORD` | Obrigatória, sem valor no exemplo | Senha do usuário de banco `zabbix` |
| `GRAFANA_ADMIN_PASSWORD` | Obrigatória, sem valor no exemplo | Senha administrativa inicial do Grafana |
| `GRAFANA_ADMIN_USER` | `admin` | Usuário administrativo inicial do Grafana |
| `TZ` | `America/Araguaina` | Fuso horário dos containers e do PHP |
| `ZBX_HOSTNAME` | `Zabbix server` | Nome técnico do host representado pelo agente local |
| `WEB_BIND_IP` | `127.0.0.1` | Endereço do host para publicar as duas interfaces web |
| `ZABBIX_WEB_PORT` | `80` | Porta HTTP do Zabbix no host |
| `GRAFANA_PORT` | `3000` | Porta HTTP do Grafana no host |
| `ZABBIX_SERVER_BIND_IP` | `0.0.0.0` | Endereço para receber conexões na porta do Zabbix Server |
| `ZABBIX_SERVER_PORT` | `10051` | Porta do host para agentes ativos, proxies e senders |
| `ZABBIX_API_TOKEN` | Vazia no primeiro início | Token que permite ao Grafana consultar o Zabbix |

O banco e o usuário da aplicação são definidos como `zabbix` no Compose. `DB_SERVER_HOST` e `ZBX_SERVER_HOST` já estão configurados com os nomes dos serviços; não precisam constar no `.env`.

O `.env` contém segredos e está no `.gitignore`. Não o publique nem compartilhe a saída completa de `docker compose config`, que pode mostrar os valores interpolados. Use `--quiet` para validar sem imprimi-los.

## 2. Iniciar a instalação nova

```powershell
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Execute cada comando somente se o anterior terminar com sucesso. A criação do banco e a importação do esquema podem levar alguns minutos. O MySQL deve aparecer como `healthy`; os demais serviços não têm healthcheck configurado, portanto o estado `Up` sozinho não comprova que a aplicação está pronta.

Para acompanhar a primeira inicialização:

```powershell
docker compose logs --tail=100 -f mysql zabbix-server zabbix-nginx zabbix-grafana
```

Use `Ctrl+C` para sair do acompanhamento; os containers continuam funcionando.

## 3. Acessar as interfaces

| Aplicação | Endereço local padrão | Credenciais iniciais |
| --- | --- | --- |
| Zabbix | <http://localhost> | Usuário `Admin`, senha `zabbix` |
| Grafana | <http://localhost:3000> | Valores de `GRAFANA_ADMIN_USER` e `GRAFANA_ADMIN_PASSWORD` |

No Zabbix, altere a senha de `Admin` imediatamente após o primeiro acesso. Essas credenciais padrão valem para um banco novo, conforme a [documentação de login do Zabbix](https://www.zabbix.com/documentation/8.0/en/manual/installation/guides/basic_config/login).

As senhas do MySQL, do usuário web do Zabbix e do usuário web do Grafana são independentes. As variáveis administrativas do Grafana só inicializam a conta em um banco novo; trocar o `.env` não redefine a senha de uma conta existente.

## 4. Configurar o agente local no Zabbix

Em **Data collection / Coleta de dados > Hosts**, edite o host existente `Zabbix server`, ou crie um host se estiver utilizando outro nome:

1. Defina o **Host name / Nome do host** exatamente como `ZBX_HOSTNAME`. O nome visível pode ser diferente.
2. Associe um grupo de hosts e habilite o monitoramento.
3. Para coleta passiva, adicione ou ajuste a interface **Agent**: DNS `zabbix-agent`, conexão por **DNS**, porta `10050`.
4. Vincule o template `Linux by Zabbix agent` para coleta passiva. Para coleta ativa, utilize o template `Linux by Zabbix agent active`; o agente já envia dados para `zabbix-server:10051`.
5. Aguarde os intervalos de atualização e confira os valores em **Monitoring / Monitoramento > Latest data / Dados recentes**.

Se o host padrão apontar para `127.0.0.1`, ajuste a interface: dentro do container do servidor, esse endereço não representa o agente separado.

O agente incluído observa o ambiente Linux do container, com as limitações de isolamento do Docker. Algumas métricas podem refletir o kernel compartilhado. Para monitorar o Windows hospedeiro, instale um agente nativo no Windows. Para monitorar o host Linux ou o Docker Engine, configure uma coleta específica; essa stack não monta o sistema de arquivos do host nem o socket Docker no agente.

## 5. Conectar o Grafana ao Zabbix

A instalação do plugin, sua habilitação na organização padrão e a fonte de dados `Zabbix` são provisionadas pelos arquivos em [`grafana/provisioning`](grafana/provisioning). A autenticação só funcionará depois que você cadastrar um token válido.

1. No Zabbix, crie um usuário dedicado, por exemplo `grafana`, com uma função que permita acesso à API.
2. Associe esse usuário a um grupo com permissão de **leitura** nos grupos de hosts que serão consultados. Não é necessário usar a conta `Admin`.
3. Na área de gerenciamento de **API tokens**, crie e gere um token vinculado a esse usuário. Defina validade e mantenha o token habilitado. O token herda as permissões do usuário, conforme a [documentação do Zabbix](https://www.zabbix.com/documentation/8.0/en/manual/web_interface/frontend_sections/users/api_tokens).
4. Copie o valor gerado para `ZABBIX_API_TOKEN` no `.env`.
5. Recrie o serviço para carregar o novo ambiente:

```powershell
docker compose up -d zabbix-grafana
```

Um simples `docker compose restart` não recarrega variáveis alteradas no `.env`.

No Grafana, localize a fonte `Zabbix` em **Connections > Data sources** e execute o teste de conexão disponível. A URL interna configurada é:

```text
http://zabbix-nginx:8080/api_jsonrpc.php
```

Esse endereço é resolvido dentro da rede Docker; não é uma URL para abrir no navegador do host. A fonte usa token de API e não acessa diretamente o MySQL. Suas configurações são gerenciadas pelo YAML (`editable: false`): altere o arquivo de provisionamento para mudar opções e reinicie o Grafana. Consulte as [opções oficiais do plugin](https://grafana.com/docs/plugins/alexanderzobnin-zabbix-app/latest/configure/).

Depois da conexão, crie um dashboard, adicione uma visualização, selecione a fonte `Zabbix` e escolha grupo, host e item com dados coletados. Ajuste o período do painel para incluir esses dados. Dashboards não são criados automaticamente.

## Acesso pela rede e HTTPS

Por padrão, as interfaces web ficam disponíveis somente no host Docker. Para acessá-las pela LAN, altere `WEB_BIND_IP` no `.env` para o endereço de rede do host Docker, por exemplo:

```dotenv
WEB_BIND_IP=192.168.1.10
```

O IP deve pertencer ao host que executa o Docker. Reaplique a configuração com `docker compose up -d` e use `http://IP:PORTA` a partir de outra máquina. No Docker Desktop, verifique também as regras do firewall do Windows.

Se a porta 80 estiver ocupada, altere `ZABBIX_WEB_PORT=8080`. O acesso passa a ser `http://localhost:8080`; a URL interna usada pelo Grafana continua igual.

O Compose atual não fornece HTTPS. Antes de disponibilizar as interfaces fora de uma rede confiável, configure certificados em um proxy reverso e ajuste as URLs públicas da aplicação. Se o proxy estiver em outro container, ele precisa alcançar os serviços pela rede Docker; `localhost` dentro dele aponta para o próprio proxy. Como alternativa para o frontend Zabbix, configure os arquivos de TLS em `/etc/ssl/nginx` e publique a porta interna `8443`.

Restrinja a porta `10051` aos agentes, proxies e senders autorizados. O valor `0.0.0.0` publica essa porta em todas as interfaces IPv4 do host. Para agentes remotos, configure TLS com PSK ou certificados conforme o cenário. O MySQL e o agente local não têm portas publicadas no host.

## Operação diária

| Objetivo | Comando |
| --- | --- |
| Verificar estado | `docker compose ps -a` |
| Ver logs recentes | `docker compose logs --tail=100` |
| Acompanhar o servidor | `docker compose logs --tail=100 -f zabbix-server` |
| Reiniciar o Grafana após editar um YAML | `docker compose restart zabbix-grafana` |
| Aplicar alterações no Compose ou `.env` | `docker compose up -d` |
| Parar temporariamente | `docker compose stop` |
| Retomar containers parados sem alterar configuração | `docker compose start` |
| Remover containers e rede, preservando volumes | `docker compose down` |

Os containers usam `restart: unless-stopped`. Os logs Docker possuem rotação de até três arquivos de 10 MB por container. Isso não limita o crescimento do banco: configure os períodos de histórico, tendências e limpeza no Zabbix conforme a capacidade do disco.

**Não use `docker compose down -v` em um ambiente com dados que deseja manter.** Essa opção remove os volumes declarados, incluindo o banco e os dados do Grafana.

## Persistência e backup

| Volume / arquivo | Conteúdo |
| --- | --- |
| Volume Docker `mysql` | Banco Zabbix: configuração, usuários, histórico e eventos |
| Volume Docker `grafana` | Banco SQLite, dashboards, usuários e plugins do Grafana |
| `grafana/provisioning` | Configuração declarativa do plugin e da fonte de dados |
| `.env` | Senhas, token e parâmetros locais |
| `docker-compose.yml` | Versões e definição dos serviços |

Volumes persistentes não substituem backups. O MySQL está configurado com `--skip-log-bin`: esta implantação não oferece replicação nem recuperação até um instante específico por logs binários.

### Exemplo de backup com parada de escrita

O procedimento abaixo causa indisponibilidade temporária das interfaces e da coleta pelo servidor. Execute cada etapa verificando o sucesso antes de continuar. Ele pressupõe que o MySQL esteja funcionando e que sua senha de root corresponda à variável existente no container.

Crie uma pasta de backup fora do projeto e pare os serviços que escrevem nos bancos:

```powershell
$backupBase = Join-Path $env:USERPROFILE 'Backups-Zabbix'
$backupDir = (New-Item -ItemType Directory -Force -Path (Join-Path $backupBase (Get-Date -Format 'yyyyMMdd-HHmmss'))).FullName
docker compose stop zabbix-agent zabbix-server zabbix-nginx zabbix-grafana
```

Exporte o MySQL para um arquivo dentro do container e copie-o para o host. Assim o SQL não passa pelo redirecionamento de texto do PowerShell:

```powershell
docker compose exec -T mysql sh -c 'export MYSQL_PWD="$MYSQL_ROOT_PASSWORD"; exec mysqldump -u root --single-transaction --routines --triggers --events --no-tablespaces --set-gtid-purged=OFF --result-file=/tmp/zabbix-backup.sql zabbix'
```

Se o dump terminar com sucesso, copie o SQL, os dados do Grafana parado e as configurações:

```powershell
docker cp zabbix-mysql:/tmp/zabbix-backup.sql "$backupDir/zabbix.sql"
docker cp zabbix-grafana:/var/lib/grafana "$backupDir/grafana-data"
Copy-Item -LiteralPath docker-compose.yml,.env -Destination $backupDir
Copy-Item -LiteralPath grafana -Destination "$backupDir/config-grafana" -Recurse
Get-ChildItem -LiteralPath $backupDir
```

O Grafana fica parado durante a cópia para manter a consistência do SQLite, conforme a [orientação oficial de backup](https://grafana.com/docs/grafana/latest/administration/back-up-grafana/). Depois das cópias, retome os serviços mesmo que precise investigar uma falha de backup:

```powershell
docker compose start zabbix-server zabbix-nginx zabbix-agent zabbix-grafana
docker compose ps
```

O dump temporário permanece em `/tmp/zabbix-backup.sql` no container MySQL; remova-o após confirmar a cópia, usando o procedimento de limpeza da sua operação. Proteja o diretório de backup, pois contém credenciais e dados de monitoramento. Guarde uma cópia em outro armazenamento e defina retenção.

Um arquivo existente não comprova que o backup pode ser restaurado. Teste a restauração em ambiente separado: importe o SQL em um banco vazio compatível e restaure os dados do Grafana com ele parado, preservando permissões. Use nomes distintos para containers e volumes de teste, bem como portas livres, para não atingir esta instalação. Confira login, hosts, histórico e dashboards antes de considerar o backup validado.

## Atualização e migração de ambiente existente

1. Registre as versões atualmente instaladas e leia as notas de atualização do Zabbix, MySQL e Grafana.
2. Faça backup e teste a restauração. Antes de mudar o Compose antigo, use suas credenciais e ferramentas compatíveis com a versão de origem para exportar o banco.
3. Se estiver migrando do MySQL 8.0, valide a versão de origem e o caminho de atualização permitido para 8.4. A troca de imagem sobre um volume antigo não deve ser tratada como instalação nova.
4. Garanta que o usuário `zabbix`, suas permissões e sua senha existam no banco. As variáveis `MYSQL_USER`, `MYSQL_PASSWORD` e `MYSQL_ROOT_PASSWORD` não recriam usuários nem alteram senhas em um diretório de dados já inicializado.
5. Atualize as versões fixadas no Compose e mantenha os três componentes Zabbix na mesma versão de manutenção.
6. Valide e aplique somente depois de preparar a migração:

```powershell
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100 mysql zabbix-server zabbix-nginx zabbix-grafana
```

Verifique também o acesso web, a chegada de dados recentes e um painel do Grafana. Atualizações podem alterar o esquema do banco; um retorno de versão pode exigir restaurar o backup anterior, em vez de apenas voltar a tag da imagem.

## Diagnóstico

| Sintoma | Verificação / ação |
| --- | --- |
| `docker` não é reconhecido | Instale o Docker, verifique o PATH e abra um novo terminal. No Windows, inicie o Docker Desktop. |
| Falha ao conectar ao daemon | Confirme que o Docker está iniciado e acessível ao usuário atual. |
| Erro de variável obrigatória | Preencha as três senhas no `.env` da pasta do projeto. |
| MySQL `unhealthy` | Consulte `docker compose logs --tail=100 mysql`; verifique disco, credenciais existentes e compatibilidade do volume. |
| MySQL `Access denied` | Compare as credenciais reais do banco com a configuração. Editar o `.env` não muda a senha de um usuário existente. |
| Zabbix indisponível logo após iniciar | Acompanhe os logs do servidor e aguarde a importação ou atualização do esquema. |
| Agente indisponível | Confira nome técnico, host habilitado, template e interface DNS `zabbix-agent:10050`. |
| Grafana informa token inválido | Verifique valor, validade, status e permissões do token; depois reaplique `docker compose up -d zabbix-grafana`. |
| Fonte conecta, mas não mostra hosts | Verifique a leitura dos grupos de hosts pelo usuário do token e confirme que há dados no Zabbix. |
| Plugin não carrega | Consulte os logs do Grafana e confira acesso ao catálogo, DNS e saída HTTPS do container. |
| Fonte não permite edição pela interface | Comportamento esperado do provisionamento; edite o YAML e reinicie o Grafana. |
| Interface inacessível pela LAN | `127.0.0.1` aceita apenas acesso local. Confira `WEB_BIND_IP`, publicação das portas e firewall. |
| Porta já está em uso | Ajuste a porta correspondente no `.env` e reaplique o Compose. |
| Painel vazio | Confira grupo, host, item, permissões e período selecionado. |

## Documentação oficial e limites da validação

- [Instalação do Zabbix em containers](https://www.zabbix.com/documentation/8.0/en/manual/installation/install/containers).
- [Requisitos do Zabbix 8](https://www.zabbix.com/documentation/8.0/en/manual/installation/requirements).
- [Controle da ordem de inicialização no Compose](https://docs.docker.com/compose/how-tos/startup-order/).
- [Imagem oficial do MySQL e inicialização por variáveis](https://hub.docker.com/_/mysql/).
- [Notas de atualização do MySQL 8.4](https://dev.mysql.com/doc/refman/8.4/en/upgrading.html).

Os arquivos YAML foram verificados estaticamente. A inicialização dos containers, a coleta, a integração Grafana–Zabbix e os procedimentos de backup/restauração ainda precisam ser validados com Docker disponível no ambiente de destino.
