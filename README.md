# UX-e-acessibilidade-desenvolvendo-interfaces-inclusivas<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Seus Direitos Digitais</title>
  
  <style>
    /* ==============================================
       1. O RESET UNIVERSAL E BOX-SIZING
       ============================================== */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box; /* Garante tamanho estável e previsível */
    }

    /* ==============================================
       2. ESTILO DA PÁGINA (FUNDO E TIPOGRAFIA)
       ============================================== */
    body {
      font-family: 'Segoe UI', system-ui, sans-serif;
      background-color: #0b0f19; /* Fundo escuro imersivo */
      color: #f1f5f9;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 40px 20px;
    }

    header {
      text-align: center;
      margin-bottom: 40px;
    }

    header h1 {
      font-size: 32px;
      color: #38bdf8; /* Azul tecnológico */
      margin-bottom: 10px;
    }

    header p {
      color: #94a3b8;
      font-size: 16px;
    }

    /* ==============================================
       3. GRID ONDE OS CARDS FICAM ALINHADOS
       ============================================== */
    .container-leis {
      display: flex;
      gap: 24px;
      flex-wrap: wrap;
      justify-content: center;
      max-width: 1100px;
      width: 100%;
    }

    /* ==============================================
       4. ESTILIZAÇÃO DOS CARDS (O MODELO DE CAIXA)
       ============================================== */
    .card-lei {
      background-color: #1e293b;
      border: 2px solid transparent;
      border-radius: 16px;
      padding: 30px; /* Conforto interno total */
      width: 100%;
      max-width: 320px;
      transition: all 0.3s ease; /* Transição suave para as pseudoclasses */
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    /* [ :HOVER ] - O card flutua e ganha sombra ao passar o mouse */
    .card-lei:hover {
      transform: translateY(-8px);
      background-color: #24334d;
      box-shadow: 0 12px 30px rgba(56, 189, 248, 0.15);
    }

    /* [ :FOCUS-WITHIN ] - Acende o card inteiro se o link interno receber foco via TAB */
    .card-lei:focus-within {
      border-color: #38bdf8;
      transform: scale(1.02);
    }

    /* Elementos internos do Card */
    .card-lei h2 {
      font-size: 22px;
      margin-bottom: 8px;
    }

    .tag-lei {
      display: inline-block;
      font-size: 11px;
      font-weight: 700;
      background-color: #334155;
      padding: 4px 8px;
      border-radius: 4px;
      margin-bottom: 15px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    /* Cores específicas para cada tag */
    .lgpd .tag-lei { color: #4ade80; } /* Verde para privacidade */
    .marco-civil .tag-lei { color: #38bdf8; } /* Azul para internet */
    .cdc .tag-lei { color: #f43f5e; } /* Vermelho/Rosa para o consumidor */

    .card-lei p {
      color: #94a3b8;
      font-size: 14px;
      line-height: 1.6;
      margin-bottom: 20px;
    }

    /* ==============================================
       5. INTERAÇÃO DOS LINKS/BOTÕES
       ============================================== */
    .btn-saber-mais {
      align-self: flex-start;
      color: #f1f5f9;
      text-decoration: none;
      font-weight: 600;
      font-size: 14px;
      padding: 10px 16px;
      background-color: #334155;
      border-radius: 8px;
      transition: all 0.2s ease;
      outline: none;
    }

    /* [ :HOVER ] no botão */
    .btn-saber-mais:hover {
      background-color: #38bdf8;
      color: #0b0f19;
    }

    /* [ :FOCUS ] - Estilo de segurança para acessibilidade por teclado */
    .btn-saber-mais:focus {
      background-color: #ffffff;
      color: #0b0f19;
      box-shadow: 0 0 0 4px #38bdf8;
    }

    /* [ :ACTIVE ] - O clique rápido que afunda o botão */
    .btn-saber-mais:active {
      transform: scale(0.95);
    }

    /* [ :VISITED ] - Mudança sutil de cor se você já acessou aquele direito */
    .btn-saber-mais:visited {
      border-left: 3px solid #a78bfa; /* Ganha um detalhe roxo na lateral */
    }
  </style>
</head>
<body>

  <header>
    <h1>Guia de Direitos Digitais</h1>
    <p>Use o mouse ou a tecla <strong>TAB</strong> para explorar as leis que protegem você na internet.</p>
  </header>

  <main class="container-leis">
    
    <section class="card-lei lgpd">
      <div>
        <span class="tag-lei">Privacidade</span>
        <h2>LGPD</h2>
        <p>Garante que você tenha controle total sobre suas informações pessoais. Permite descobrir o que as empresas sabem sobre você, corrigir erros e até exigir a exclusão dos seus dados salvos.</p>
      </div>
      <a href="#lgpd-info" class="btn-saber-mais">Ver meus dados →</a>
    </section>

    <section class="card-lei marco-civil">
      <div>
        <span class="tag-lei">Infraestrutura</span>
        <h2>Marco Civil</h2>
        <p>A "Constituição da Internet". Assegura a neutralidade da rede (sua operadora não pode deixar seu app lento de propósito) e protege sua liberdade de expressão, além de guardar em sigilo seu histórico.</p>
      </div>
      <a href="#marco-info" class="btn-saber-mais">Explorar princípios →</a>
    </section>

    <section class="card-lei cdc">
      <div>
        <span class="tag-lei">E-commerce</span>
        <h2>Código do Consumidor</h2>
        <p>Diz que comprar online é igual a comprar na loja física. Dá direito à clareza nos preços e prazos e garante o famoso "Direito de Arrependimento", onde você pode devolver o produto em até 7 dias.</p>
      </div>
      <a href="#cdc-info" class="btn-saber-mais">Conhecer garantias →</a>
    </section>

  </main>

</body>
</html>
