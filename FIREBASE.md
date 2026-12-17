# Firebase do formulário "Ouvindo a Voz de Deus"

Os pedidos de estudo bíblico ficam guardados no Firebase, no projeto **iasd-primavera**
(banco Firestore em São Paulo). O console fica em https://console.firebase.google.com/project/iasd-primavera.

## Segurança
- **Login anônimo:** quando alguém se cadastra, o Firebase cria um login invisível para aquele aparelho.
  O cadastro fica ligado a ele: só o mesmo aparelho consegue ver e alterar o próprio cadastro.
- **Ninguém descobre quem está cadastrado:** de outro aparelho, um telefone cadastrado e um não cadastrado
  dão a mesma resposta. Se a pessoa tentar cadastrar um número que já existe, vê "fale com a igreja".
- **Só administradores** listam, marcam e apagam os pedidos (regras no arquivo `firestore.rules`).
- **Chave do Firebase travada:** só funciona a partir de `gugaftv01.github.io` e dos endereços do próprio
  Firebase, e só para os serviços que o formulário usa (Google Cloud → APIs e serviços → Credenciais).
  Se o site mudar de endereço (domínio próprio), adicione o novo endereço nessa chave.

## Administradores
- **Entrar só com Google:** a Área do administrador tem apenas o botão **Entrar com Google** (não tem mais e-mail e senha).
  Quem não é administrador vê só esse botão; se entrar com uma conta sem acesso, aparece "Esta conta não tem acesso"
  e a conta sai na hora. Nada do painel aparece antes dessa conferência, e as regras do banco (`firestore.rules`)
  só aceitam administradores que entraram com Google.
- **Principal:** a sua conta, identificada no `firestore.rules` pelo código da conta (UID), sem o e-mail aparecer no código.
  Se, ao entrar com Google, a sua conta ganhar um UID diferente (Authentication → Users), troque o UID no
  `firestore.rules` e em `DONO_UID` no `index.html`.
- **Outros:** o administrador principal adiciona e remove na Área do administrador, botão **Administradores**,
  usando o e-mail da conta Google da pessoa (Gmail). Não precisa criar senha: ela entra com **Entrar com Google**.
- **Atalho no celular:** abra `admin.html` no site (ou o botão **Atalho no celular** no painel) e siga as instruções.

### Ligar o login com Google (no console do Firebase)
1. **Authentication → Sign-in method → Adicionar novo provedor → Google**: ative e salve.
2. **Authentication → Settings → Domínios autorizados**: confira que estão `iasdprimavera.guga-sites.com.br` e
   `gugaftv01.github.io` (além dos do próprio Firebase).
3. Entre no site com Google e confira em **Authentication → Users** que a sua conta continua com o mesmo UID.
4. Só depois: **Sign-in method → E-mail/senha → desativar**. **Não desative o Anônimo**: o formulário precisa dele.

## Onde ficam os dados
No console, em **Firestore Database → Dados**:
- `pedidos`: os cadastros. O nome do documento é o telefone.
- `admins`: os administradores extras (o nome do documento é o e-mail).

## Ainda dá para fazer (precisa de você no console)
- **App Check (reCAPTCHA):** barra robôs que tentem encher o banco de cadastros falsos.
  1. Crie uma chave reCAPTCHA v3 em https://www.google.com/recaptcha/admin com o domínio `gugaftv01.github.io`.
  2. No console do Firebase: **App Check → Apps → Site IASD Primavera → reCAPTCHA**, cole a chave secreta.
  3. Mande a chave do site para ligar o App Check no formulário.
- **Aviso por e-mail de cadastro novo:** precisa do plano pago do Firebase (Blaze). Hoje o aviso aparece como
  um número vermelho no botão **Área do administrador**, para quem já entrou como admin naquele aparelho.

## Contas sem acesso na Área do administrador
- Quando alguém entra com uma conta Google que não é de administrador, isso fica no painel **🔒 Segurança**,
  em **Contas sem acesso** (coleção `tentativas` no Firestore), com a conta, o aparelho e a hora.

## Aviso de cadastro novo no WhatsApp
- No final do cadastro, a pessoa tem o botão **Enviar meus dados pelo WhatsApp**, que abre o WhatsApp dela com a mensagem pronta para o número 55 61 99889-8416.
- Envio automático (opcional, quando o CallMeBot tiver vagas):
- Cada cadastro novo (ou atualizado) manda uma mensagem organizada para o WhatsApp **55 61 99889-8416**, pelo serviço gratuito **CallMeBot**.
- Para ligar: o dono desse WhatsApp ativa o CallMeBot (https://www.callmebot.com/blog/free-api-whatsapp-messages/)
  e coloca a chave recebida em `var WHATS_AVISO={telefone:'5561998898416',apikey:'...'}` no `index.html`.
- Sem a chave, nada é enviado (o painel continua mostrando tudo).

## Proteções do OWASP Top 10 (2025)
- **A01/A10 – Anti-robô (App Check + reCAPTCHA):** o banco só aceita pedidos que vêm do site depois da verificação do
  Google reCAPTCHA. Programas e robôs que tentam gravar direto são recusados. O selo do reCAPTCHA fica escondido e o aviso
  aparece em texto na primeira tela e na Política de privacidade.
- **A02 – Regra de segurança (CSP):** a página só carrega código e se conecta aos endereços do Firebase, do Google e do WhatsApp.
- **A03/A08 – Impressão digital (SRI):** as bibliotecas do Firebase só rodam se forem exatamente as originais.
- **A05/A08 – Dados conferidos no servidor:** nome só com letras, telefone no formato `(61) 99999-9999`, dias e horários
  só da lista do formulário, horário escrito à mão curto e sem fórmulas. A planilha do Excel também neutraliza fórmulas.
- **A07 – Login:** a Área do administrador só aceita conta Google (a senha e a verificação em duas etapas ficam com o
  Google); as regras do banco exigem login com Google para qualquer ação de administrador; o admin sai sozinho
  depois de 1 hora sem uso.
- **A09 – Registro:** o painel **🔒 Segurança** mostra as últimas entradas no admin e as contas sem acesso que tentaram entrar.
- **A10 – Sem travar:** se a internet, o Firebase ou o reCAPTCHA não responderem, o formulário avisa em vez de ficar parado.
