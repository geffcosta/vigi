# Como testar o Vigi

Roteiro para testar o sistema completo com **um celular Android** (papel do
idoso) e **um computador ou outro celular** (papel da família).

## O que você precisa

- Celular **Android** com chip (para o SMS) e internet.
- O arquivo **`app-release.apk`** do Vigi.
- Um navegador (Chrome, Edge ou Safari) para o **Vigi Família**:
  - endereço publicado no Render (peça ao autor), ou
  - rodando localmente: `flutter run -d chrome -t lib/main_family.dart`.
- Dois e-mails. Dica com Gmail: `seuemail+idoso@gmail.com` e
  `seuemail+familia@gmail.com` chegam na mesma caixa, mas são contas diferentes.

## 1. Instalar o app do idoso

1. Desinstale versões anteriores do Vigi (se forem assinadas por outra chave).
2. Envie o `app-release.apk` para o celular e toque nele. Permita **instalar
   apps desconhecidos** quando o Android pedir.
3. Abra o **Vigi** e toque em **Criar conta** (e-mail `+idoso`). Confirme pelo
   e-mail e entre.
4. Na primeira vez aparece a tela **"Para o Vigi cuidar de você"**, que explica
   cada permissão antes de o Android perguntar. Toque em **Permitir** em cada
   cartão (notificações, SMS, localização, alarmes, tela cheia e bateria) e em
   **Continuar**. Para voltar a ela: aba **Pessoas** → **Ver permissões**.
5. Se o Android **bloquear o SMS** (app instalado fora da Play Store):
   **⋮ → Permitir configurações restritas** nos ajustes do app, e permita o SMS
   de novo. A própria tela mostra esse caminho.

## 2. Cadastrar uma pessoa de vigília

Aba **Pessoas** → **Adicionar pessoa** (nome e telefone com DDD, ou número
internacional com `+`). Use um número que receba SMS (de preferência de outro
chip). O Vigi só começa a vigiar com ao menos uma pessoa cadastrada.

## 3. Vincular a família

1. **No celular:** aba **Pessoas** → **Convidar a família**. Anote o código de
   convite (6 letras, ex.: `K7P2QX`).
2. **No Vigi Família (navegador):** crie a conta (e-mail `+familia`) e toque em
   **Acompanhar uma pessoa** → código → **Enviar pedido**.
3. **No celular:** **Ver o pedido** → **Permitir**.
4. O painel passa a mostrar a pessoa acompanhada.

## 4. Roteiro de testes

Para não esperar uma hora, use um intervalo de **1 minuto**: aba **Modos** →
**Rotina padrão** → diminua o intervalo até **1 min** → **Começar a vigiar**.
Com 1 minuto, a escada inteira leva 2 minutos:

| Momento | Estado | No celular |
|---|---|---|
| 0:00 | Vigiando | Anel de tempo e o horário do próximo check-in |
| 1:00 | Sua vez | Tela âmbar "Tudo bem por aí?", som suave, botão **Estou bem** |
| 1:40 | Última chamada | Alarme e vibração longa; tela cheia mesmo bloqueado |
| 2:00 | Alerta | Tela vermelha: quem foi avisado e a que horas |
| 4:00 | (servidor) | Se o celular não avisou, o servidor avisa a família |

No modo Rotina normal (1 h) a tolerância é de 15 minutos: 15:00 chamada, 15:10
última chamada, 15:15 contatos avisados.

| # | Ação | Resultado esperado |
|---|---|---|
| 1 | **Começar a vigiar** | Coruja de olhos abertos, anel e horário; o painel mostra "… está bem." |
| 2 | Na chamada, toque em **Estou bem** | A coruja pisca ("Que bom") e o ciclo recomeça; o painel mostra "Confirmou às…" |
| 3 | Deixe o ciclo vencer sem responder | Chamada → última chamada → tela vermelha; **SMS** com endereço e mapa ao contato; o painel mostra "… não respondeu ao check-in." |
| 4 | **Estou seguro, cancelar o pedido** | O contato recebe um SMS dizendo que está tudo bem; o painel volta ao normal |
| 5 | **Pedir ajuda** (rodapé) → toque rápido | Nada é enviado: "Toques rápidos não pedem ajuda por engano." |
| 6 | **Pedir ajuda** → segure o botão por **3 segundos** | Contagem 3, 2, 1 com vibração; SMS ao contato; o painel mostra "… pediu ajuda" e a localização |
| 7 | Na chamada, toque em **Preciso de mais 10 minutos** | O prazo é estendido uma única vez; na chamada seguinte o botão não aparece |
| 8 | Use os botões da **notificação** ("Estou bem" / "+10 min") | Mesmo efeito dos botões do app |
| 9 | Aba **Modos** → **Sono** | Tema noturno (escuro, sem branco puro) e o novo horário antes de confirmar |
| 10 | Adicione o **widget** Vigi (2x2) e toque nele durante a vigília | O app abre normalmente, sem "página não encontrada" |
| 11 | Na chamada, toque no widget (todo âmbar, "Estou bem") | O app abre e confirma o check-in |
| 12 | Ligue o **modo avião** com um ciclo de 1 minuto e deixe vencer | Faixa "Sem internet"; o alarme toca e o SMS ainda sai; o painel atualiza quando a internet voltar |
| 13 | Com o celular desligado ou sem rede e sem SMS, deixe vencer | Em até ~5 min o **servidor** detecta e o painel mostra a emergência |
| 14 | Retire uma permissão nos ajustes do Android e volte ao app | Faixa âmbar no topo, dizendo o que falta, com o botão **Permitir** |
| 15 | Aumente a **fonte do sistema** ao máximo | Nenhum texto cortado; botões principais visíveis |
| 16 | **Pessoas** → **Ver quem acompanha você** → **Remover** | A pessoa some do painel da família |

## 5. Problemas comuns

| Sintoma | O que fazer |
|---|---|
| O Android não instala o APK novo por cima | O APK anterior foi assinado com outra chave. Desinstale o antigo e instale o novo. |
| O Android bloqueia o SMS | **Configurações → Apps → Vigi → ⋮ → Permitir configurações restritas**, e permita o SMS. |
| SMS não chega | Verifique sinal da operadora e saldo; SMS internacional pode ser bloqueado pela operadora. Confira a permissão em **Pessoas → Ver permissões**. |
| O botão "Começar a vigiar" pede para escolher uma pessoa | Cadastre uma pessoa de vigília (passo 2). |
| "Código Vigi não encontrado" | Confira as 6 letras/números em **Pessoas → Convidar a família** no celular. |
| Painel não atualiza | Recarregue a página com **Ctrl + Shift + R**. |
| Alarme atrasa ou não toca com o app fechado | Abra **Pessoas → Ver permissões** e permita **Alarmes**, **Alarme em tela cheia** e **Bateria sem restrição**. |
| A família recebe o alerta enquanto a chamada ainda toca | O banco está sem a migration `20261112000000_state_ladder` (veja a seção 6). |

## 6. Para quem administra o Supabase

Para criar contas de teste já confirmadas (sem e-mail), use o script
[`scripts/sql/criar_usuarios_teste.sql`](../scripts/sql/criar_usuarios_teste.sql)
no **SQL Editor** do Supabase, preenchendo os campos marcados com ✏️.

Depois de atualizar o app para a versão 2.1, aplique a migration da escada de
estados e publique de novo a função de push:

```bash
supabase db push
supabase functions deploy notify-emergency-contacts --use-api
```

Para verificar a infraestrutura do dead man's switch:

```sql
select public.guardiao_health();
```
