# Termos de uso e privacidade — LegacySP Launcher

*Última atualização: 27/12/2026*

Este documento explica o que o **LegacySP Launcher** ("launcher") faz no seu computador, quais
informações ele usa e quais são as regras de uso. Ao baixar e usar o launcher, você concorda com
estes termos. Se não concordar, é só não usar: você continua podendo entrar na cidade direto pelo
FiveM.

A cidade **LegacySP** e o **LegacySP Launcher** são produtos da **FTWNationalProductions**,
responsável pelo launcher e por estes termos.

## 1. O que é o launcher

O launcher é um programa gratuito da **FTWNationalProductions** para os jogadores da cidade **LegacySP**.
Ele facilita a entrada no servidor de roleplay e resolve problemas comuns do FiveM. Ele **não** substitui o FiveM
nem o GTA V: os dois precisam estar instalados e funcionando no seu PC.

O launcher **não tem vínculo** com a Rockstar Games, a Take-Two Interactive ou a Cfx.re (FiveM).
GTA, Grand Theft Auto e FiveM são marcas dos seus respectivos donos. O nome e a marca LegacySP
pertencem à FTWNationalProductions. Sua conta Rockstar, sua conta Cfx.re e o próprio jogo continuam
seguindo os termos dessas empresas.

## 2. O que ele faz no seu computador

Tudo abaixo acontece **só quando você clica** no botão correspondente (e, nas ações que apagam ou
fecham algo, depois de você confirmar), com uma exceção: o diagnóstico também lê os registros quando o
jogo fecha.

- **Entrar na cidade:** abre o FiveM já conectado ao servidor.
- **Limpar cache / Limpeza completa:** apaga pastas de cache do FiveM (`cache`, `server-cache`,
  `server-cache-priv` e, na completa, `nui-storage` e `crashes`). A pasta `game-storage` nunca é
  apagada. Os arquivos do GTA V não são tocados.
- **Fechar FiveM:** encerra os processos do FiveM, como o Gerenciador de Tarefas faria.
- **Modo otimização** (desligado por padrão): ao entrar, coloca o GTA em prioridade alta, pode trocar
  o plano de energia para alto desempenho (e volta ao anterior quando o jogo fecha), marca a placa de
  vídeo dedicada para o FiveM nas configurações do Windows e, enquanto o jogo roda, deixa navegadores e
  launchers com prioridade mais baixa (Discord, OBS e Spotify ficam de fora; tudo volta quando o jogo fecha).
- **Gráficos do GTA:** troca opções gráficas do arquivo de configurações do FiveM. Antes da primeira
  troca, o launcher guarda uma cópia do seu arquivo original e o botão **Restaurar meus gráficos**
  devolve ele exatamente como era.
- **Game Bar, Modo de Jogo e jogos em janela:** liga ou desliga essas opções do Windows, as mesmas de
  *Configurações → Jogos* e *Configurações → Tela → Elementos gráficos*.
- **Fechar programas pesados:** fecha só os programas que você marcar na lista, inclusive o que ficaria
  rodando na bandeja ou em segundo plano, sem salvar o que estiver aberto neles. Navegador que continuar
  com uma janela aberta não é forçado.
- **Diagnóstico de erros:** quando você clica em analisar, e também sozinho quando o jogo fecha com o
  launcher aberto, lê os registros recentes do FiveM (ou a mensagem que você colar), mostra até onde o
  jogo chegou e sugere o que fazer. A análise acontece no seu PC e nada é enviado. São
  sugestões: não há garantia de que vão resolver.
- **Checagem do PC:** só lê informações do computador (monitor, bateria, memória, disco e driver de
  vídeo). Se você clicar em **Usar X Hz**, o launcher troca a taxa do monitor e pergunta se a tela ficou
  boa; sem resposta em 15 segundos, volta sozinho para a taxa de antes.
- **Limpeza do PC:** apaga o cache de shaders da placa de vídeo e arquivos temporários do Windows com
  mais de 1 dia. O Windows e o driver recriam esses arquivos quando precisam.
- **Pacote para a staff:** cria um arquivo `.zip` na sua Área de Trabalho (veja a seção 4).
- **Me avise:** enquanto estiver ligado, confere o status da cidade a cada 15 segundos, mesmo minimizado, e
  mostra uma notificação do Windows quando ela voltar ou abrir vaga.
- **Atualizar:** baixa a versão nova do launcher, confere se o arquivo é o original e troca o
  programa.

O launcher **não** pede permissão de administrador, **não** se instala, **não** inicia com o
Windows, **não** lê nem altera a memória do jogo e **não** mexe em arquivos fora das pastas citadas
acima.

Todas as mudanças de configuração podem ser desfeitas pelo próprio launcher ou pelas configurações
do Windows. Mesmo assim, elas alteram configurações do seu PC e quem decide usar cada uma é você
(veja a seção 5).

## 3. Privacidade: quais dados o launcher usa

**O launcher não coleta, não armazena em servidor nenhum e não vende seus dados.** Ele não tem conta,
login, propaganda nem rastreamento.

Para funcionar, ele se conecta a alguns endereços. Como em qualquer acesso à internet, esses
serviços recebem o endereço IP do seu computador:

| Para quê | Para onde |
|---|---|
| Notícias, links da cidade e verificação de atualização | GitHub (repositório público da LegacySP / FTWNationalProductions) |
| Status da cidade (online, jogadores, ping) | Lista oficial de servidores da Cfx.re e o próprio servidor da cidade |
| Imagens do banner e da logo, se configuradas | O endereço da imagem definido pela equipe |
| Links de Discord, site e loja | Só abrem no seu navegador quando você clica |

Esses serviços têm as próprias políticas de privacidade. A FTWNationalProductions e a equipe da LegacySP não recebem nenhum
relatório de uso do launcher.

**No seu computador**, o launcher guarda:
- suas preferências (as opções que você liga e desliga);
- a cópia de segurança do seu arquivo de gráficos, se você usou as predefinições;
- uma cópia das notícias e imagens baixadas, para abrir mais rápido.

Tudo fica em `%APPDATA%\LegacySP`. Para apagar, feche o launcher e exclua essa pasta.

## 4. Pacote para a staff

O botão **Pacote para a staff** junta num `.zip`, na sua Área de Trabalho:
- os registros (logs) mais recentes do FiveM;
- os relatórios de travamento (crash) da última semana;
- um resumo do PC: versão do Windows, processador, memória, placa de vídeo e driver, espaço em disco
  e versão do launcher.

**O launcher não envia esse arquivo para ninguém.** Ele só fica no seu PC, e você decide se quer
mandá-lo para a staff, por exemplo anexando num ticket. Os logs do FiveM podem conter informações
como seu nome no jogo, servidores que você acessou e o nome de usuário do Windows em caminhos de
pasta. Se preferir, abra o `.zip` e confira antes de enviar.

## 5. Responsabilidade pelas alterações no seu PC

O launcher é uma **ferramenta**. A FTWNationalProductions e a LegacySP apenas a disponibilizam e
deixam você livre para fazer, ou não, as alterações que quiser no seu próprio computador. Nenhuma
otimização, ajuste do Windows, troca de gráficos, troca do monitor, limpeza ou fechamento de programa
acontece sem que **você** ligue a opção ou clique no botão.

Por isso:

- A decisão de usar cada opção, e o resultado dela no seu computador, são **responsabilidade sua**.
  Leia a descrição de cada opção antes de usar. Se não tiver certeza, deixe como está ou peça ajuda à
  staff antes.
- A FTWNationalProductions e a equipe da LegacySP **não se responsabilizam** por danos, perda de
  dados, mau funcionamento, travamentos ou queda de desempenho no seu computador causados pelas
  alterações que você escolher fazer, inclusive por falta de experiência com as configurações do
  próprio PC, nem por mudanças feitas fora do launcher, dentro do que a lei permite.
- Sempre que possível, o launcher oferece um jeito de desfazer: **Restaurar meus gráficos**, desligar
  a opção, a volta automática da taxa do monitor. O Windows também permite desfazer os ajustes pelas
  próprias configurações. As limpezas apagam só arquivos que o FiveM, o Windows e o driver de vídeo
  recriam sozinhos.

## 6. Regras de uso

- O launcher é fornecido **de graça e "como está"**, sem garantia de que vai funcionar em todos os
  computadores ou de que vai resolver todo problema do jogo.
- Baixe o launcher **só pelos canais oficiais da cidade** (repositório oficial no GitHub ou link
  divulgado pela staff). Versões de outros lugares podem ter sido modificadas.
- O launcher, seu nome e seu visual são da FTWNationalProductions. É proibido modificar, redistribuir como se fosse seu ou usar o launcher para prejudicar o servidor
  ou outros jogadores.
- As **regras da cidade** (conduta no roleplay, punições, loja e doações) são separadas destes termos
  e continuam valendo dentro do servidor.

## 7. Mudanças nestes termos

Estes termos podem mudar quando o launcher ganhar funções novas. A data no topo indica a versão
atual, e o link **Termos e privacidade** no launcher sempre abre a versão mais recente. Quando os
termos mudarem, o launcher pede que você leia e aceite a nova versão antes de continuar usando; se não
concordar, é só fechar e não usar o launcher.

## 8. Contato

Dúvidas sobre o launcher ou sobre estes termos: fale com a staff pelo Discord oficial da LegacySP, que
encaminha para a FTWNationalProductions quando for preciso.

---

© 2026 FTWNationalProductions. LegacySP é um produto FTWNationalProductions.
