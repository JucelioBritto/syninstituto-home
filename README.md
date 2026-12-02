# syninstituto-home
Portal Home Institucional e Menu Vivo do Ecossistema Syn Instituto
<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Syn Instituto — Despertando a Sinfonia da Existência</title>
  <meta name="description" content="Somos uma Instituição de Sabedoria e Resultado, apoiada na pesquisa, na observação e no experimento. Diga Syn para você." />
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts: Cormorant Garamond & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            syn: {
              cream: '#F9F8F4',
              sand: '#F2EFE9',
              moss: '#1B4332',
              sage: '#2D6A4F',
              sageLight: '#E8F0EC',
              cyan: '#0E4D64',
              cyanMid: '#136F8A',
              cyanLight: '#E6F1F5',
              gold: '#C59B27',
              goldLight: '#F7F1DF',
              ink: '#1C2522',
              muted: '#52635D'
            }
          },
          fontFamily: {
            serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'system-ui', 'sans-serif'],
          },
          animation: {
            'breathe': 'breathe 4.5s ease-in-out infinite',
            'float-slow': 'floatSlow 8s ease-in-out infinite',
            'spin-slow': 'spin 40s linear infinite',
            'pulse-ring': 'pulseRing 3s cubic-bezier(0.24, 0, 0.38, 1) infinite',
          },
          keyframes: {
            breathe: {
              '0%, 100%': { transform: 'scale(1)', boxShadow: '0 10px 30px -5px rgba(14, 77, 100, 0.35), 0 0 0 0 rgba(197, 155, 39, 0.4)' },
              '50%': { transform: 'scale(1.04)', boxShadow: '0 16px 40px -5px rgba(27, 67, 50, 0.45), 0 0 0 12px rgba(197, 155, 39, 0)' },
            },
            floatSlow: {
              '0%, 100%': { transform: 'translateY(0px)' },
              '50%': { transform: 'translateY(-10px)' },
            },
            pulseRing: {
              '0%': { transform: 'scale(0.95)', opacity: '0.75' },
              '70%': { transform: 'scale(1.35)', opacity: '0' },
              '100%': { transform: 'scale(1.35)', opacity: '0' },
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Geometria Sagrada Hexagonal Sutil no Fundo */
    .sacred-hex-bg {
      background-color: #F9F8F4;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='84' height='145' viewBox='0 0 84 145'%3E%3Cg fill='none' stroke='%231B4332' stroke-opacity='0.045' stroke-width='1'%3E%3Cpath d='M42 0L84 24.25V72.75L42 97L0 72.75V24.25L42 0Z'/%3E%3Cpath d='M42 48L84 72.25V120.75L42 145L0 120.75V72.25L42 48Z'/%3E%3Ccircle cx='42' cy='48.5' r='14' stroke='%23C59B27' stroke-opacity='0.06'/%3E%3C/g%3E%3C/svg%3E");
    }

    /* Glassmorphism Clínico-Natural */
    .glass-panel {
      background: rgba(249, 248, 244, 0.88);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid rgba(197, 155, 39, 0.25);
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.78);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(27, 67, 50, 0.08);
      transition: all 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .glass-card:hover {
      background: rgba(255, 255, 255, 0.96);
      border-color: rgba(197, 155, 39, 0.45);
      transform: translateY(-4px);
      box-shadow: 0 20px 40px -15px rgba(14, 77, 100, 0.12);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F2EFE9;
    }
    ::-webkit-scrollbar-thumb {
      background: #2D6A4F;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #0E4D64;
    }

    /* Hexágono Interativo para Valores */
    .hex-badge {
      clip-path: polygon(50% 0%, 95% 25%, 95% 75%, 50% 100%, 5% 75%, 5% 25%);
    }
  </style>
</head>
<body class="sacred-hex-bg text-syn-ink font-sans antialiased selection:bg-syn-moss selection:text-white overflow-x-hidden">

  <!-- ===================================================================== -->
  <!-- 1. CABEÇALHO MINIMALISTA FIXO                                         -->
  <!-- ===================================================================== -->
  <header id="main-header" class="fixed top-0 inset-x-0 z-40 transition-all duration-300 bg-syn-cream/85 backdrop-blur-md border-b border-syn-moss/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
      
      <!-- Logotipo Geométrico Hexagonal -->
      <a href="#jardim" class="flex items-center gap-3.5 group focus:outline-none">
        <div class="relative w-11 h-11 flex items-center justify-center">
          <!-- Hexágono SVG Sagrado -->
          <svg viewBox="0 0 48 48" class="w-11 h-11 text-syn-moss transition-transform duration-500 group-hover:rotate-30" fill="none">
            <polygon points="24,2 43,13 43,35 24,46 5,35 5,13" stroke="currentColor" stroke-width="1.8" fill="#FFFFFF" />
            <polygon points="24,8 37.5,16 37.5,32 24,40 10.5,32 10.5,16" stroke="#C59B27" stroke-width="1.2" stroke-dasharray="2 2" />
            <circle cx="24" cy="24" r="5" fill="#0E4D64" />
            <circle cx="24" cy="24" r="2" fill="#C59B27" />
          </svg>
        </div>
        <div class="flex flex-col">
          <span class="font-serif text-xl sm:text-2xl font-bold tracking-wide text-syn-moss leading-none">
            SYN INSTITUTO
          </span>
          <span class="text-[11px] uppercase tracking-[0.22em] text-syn-gold font-semibold mt-1">
            Sim para a Vida
          </span>
        </div>
      </a>

      <!-- Navegação Desktop -->
      <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-syn-muted">
        <a href="#jardim" class="hover:text-syn-moss transition-colors py-2">O Jardim</a>
        <a href="#essencia" class="hover:text-syn-moss transition-colors py-2">Missão & Visão</a>
        <a href="#pilares" class="hover:text-syn-moss transition-colors py-2">Os 6 Pilares</a>
        <a href="#ecossistema" class="hover:text-syn-moss transition-colors py-2">Ecossistema Vivo</a>
      </nav>

      <!-- Ações do Cabeçalho -->
      <div class="flex items-center gap-3">
        <button 
          onclick="toggleLivingMenu(true)"
          class="inline-flex items-center gap-2.5 px-4 sm:px-5 py-2.5 rounded-full bg-gradient-to-r from-syn-moss to-syn-cyan text-white text-xs sm:text-sm font-medium shadow-md hover:shadow-lg hover:brightness-110 transition-all cursor-pointer"
        >
          <span class="w-2 h-2 rounded-full bg-syn-gold animate-ping"></span>
          <span>Abrir Menu Vivo</span>
        </button>

        <!-- Botão Mobile Menu -->
        <button 
          id="mobile-nav-btn"
          onclick="toggleMobileNav()"
          aria-label="Abrir navegação"
          class="lg:hidden p-2.5 rounded-xl border border-syn-moss/15 text-syn-moss hover:bg-syn-sageLight transition-colors"
        >
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </div>

    <!-- Drawer Navegação Mobile -->
    <div id="mobile-nav-drawer" class="hidden lg:hidden bg-syn-cream border-b border-syn-moss/10 px-6 py-4 space-y-3 shadow-lg">
      <a href="#jardim" onclick="toggleMobileNav()" class="block py-2 text-sm font-medium text-syn-ink hover:text-syn-moss">O Jardim (Início)</a>
      <a href="#essencia" onclick="toggleMobileNav()" class="block py-2 text-sm font-medium text-syn-ink hover:text-syn-moss">Missão, Visão & Valores</a>
      <a href="#pilares" onclick="toggleMobileNav()" class="block py-2 text-sm font-medium text-syn-ink hover:text-syn-moss">Os 6 Pilares da Sinfonia</a>
      <a href="#ecossistema" onclick="toggleMobileNav()" class="block py-2 text-sm font-medium text-syn-ink hover:text-syn-moss">Jardim das Ferramentas</a>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- 2. HERO SECTION ("DESPERTANDO A SINFONIA DA EXISTÊNCIA")              -->
  <!-- ===================================================================== -->
  <main id="jardim" class="pt-28 pb-20 sm:pt-36 sm:pb-28 relative overflow-hidden">
    
    <!-- Elementos Orgânicos Decorativos de Fundo -->
    <div class="pointer-events-none absolute top-24 -left-24 w-96 h-96 rounded-full bg-syn-sage/10 blur-3xl"></div>
    <div class="pointer-events-none absolute top-40 -right-24 w-[28rem] h-[28rem] rounded-full bg-syn-cyan/10 blur-3xl"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
      <div class="grid lg:grid-cols-12 gap-12 lg:gap-10 items-center">
        
        <!-- Coluna Narrativa Institucional -->
        <div class="lg:col-span-7 text-center lg:text-left">
          <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-syn-goldLight border border-syn-gold/30 text-syn-moss text-xs sm:text-sm font-medium mb-6 shadow-xs">
            <i data-lucide="sparkles" class="w-3.5 h-3.5 text-syn-gold"></i>
            <span>Diga Syn para você • Despertando a Verdade Interior</span>
          </div>

          <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-syn-moss leading-[1.12] tracking-tight mb-6">
            Syn Instituto: <br class="hidden sm:inline" />
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-syn-moss via-syn-cyan to-syn-sage italic font-semibold">
              Despertando a Sinfonia da Existência
            </span>
          </h1>

          <p class="text-base sm:text-lg text-syn-muted leading-relaxed max-w-2xl mx-auto lg:mx-0 mb-8 font-normal">
            Somos uma <strong class="text-syn-ink font-semibold">Instituição de Sabedoria e Resultado</strong>, apoiada na pesquisa, na observação e no experimento. Caminhamos na direção da simplicidade e eficiência, servindo aos que desejam equilíbrio, vitalidade e bem-estar.
          </p>

          <!-- Botões Principais -->
          <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
            <button 
              onclick="toggleLivingMenu(true)"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-7 py-4 rounded-2xl bg-syn-moss text-white font-medium text-sm sm:text-base shadow-lg shadow-syn-moss/20 hover:bg-syn-cyan transition-all duration-300 cursor-pointer group"
            >
              <i data-lucide="compass" class="w-5 h-5 text-syn-gold group-hover:rotate-45 transition-transform"></i>
              <span>Explorar Ferramentas do Ecossistema</span>
            </button>

            <a 
              href="#essencia"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-4 rounded-2xl bg-white/80 text-syn-moss border border-syn-moss/20 font-medium text-sm sm:text-base hover:bg-syn-sageLight/60 hover:border-syn-gold/50 transition-all duration-300"
            >
              <span>Conhecer Nossa Essência</span>
              <i data-lucide="arrow-down" class="w-4 h-4 text-syn-gold"></i>
            </a>
          </div>

          <!-- Indicadores de Arquitetura Viva -->
          <div class="mt-10 pt-8 border-t border-syn-moss/10 grid grid-cols-3 gap-4 max-w-lg mx-auto lg:mx-0 text-left">
            <div>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-syn-cyan">6 Pilares</p>
              <p class="text-xs text-syn-muted mt-0.5">Sinfonia & Ciência</p>
            </div>
            <div>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-syn-moss">8 Valores</p>
              <p class="text-xs text-syn-muted mt-0.5">Fundamentos Vivos</p>
            </div>
            <div>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-syn-gold">Hub 360°</p>
              <p class="text-xs text-syn-muted mt-0.5">Ecossistema Integrado</p>
            </div>
          </div>
        </div>

        <!-- Coluna Visual: Mandala Interativa do Jardim de Entrada -->
        <div class="lg:col-span-5 flex justify-center">
          <div class="relative w-full max-w-md aspect-square flex items-center justify-center">
            
            <!-- Círculos Orbitais -->
            <div class="absolute inset-4 rounded-full border border-dashed border-syn-gold/35 animate-spin-slow"></div>
            <div class="absolute inset-12 rounded-full border border-syn-cyan/20"></div>
            <div class="absolute inset-20 rounded-full bg-gradient-to-br from-syn-sageLight/80 to-syn-cyanLight/80 backdrop-blur-md border border-white shadow-inner"></div>

            <!-- Cartão Central Flutuante -->
            <div class="relative z-10 glass-panel rounded-3xl p-6 sm:p-7 max-w-[270px] text-center shadow-xl animate-float-slow">
              <div class="w-12 h-12 mx-auto mb-3 rounded-2xl bg-gradient-to-br from-syn-moss to-syn-cyan text-white flex items-center justify-center shadow-md">
                <i data-lucide="flower-2" class="w-6 h-6 text-syn-gold"></i>
              </div>
              <p class="text-[11px] uppercase tracking-[0.2em] text-syn-gold font-semibold">Portal Central</p>
              <h2 class="font-serif text-2xl font-bold text-syn-moss mt-1">syninstituto.com.br</h2>
              <p class="text-xs text-syn-muted mt-2 leading-relaxed">
                Seu ponto de partida para avaliações emocionais, soluções personalizadas, pesquisas e terapias integrativas.
              </p>
              <button 
                onclick="toggleLivingMenu(true)"
                class="mt-4 w-full py-2.5 px-4 rounded-xl bg-syn-sageLight text-syn-moss hover:bg-syn-moss hover:text-white text-xs font-semibold transition-colors cursor-pointer flex items-center justify-center gap-1.5"
              >
                <span>Acessar Aplicativos</span>
                <i data-lucide="arrow-up-right" class="w-3.5 h-3.5"></i>
              </button>
            </div>

            <!-- Satélites Orbitais Clicáveis -->
            <a href="https://mapaemocional-me.base44.app/" target="_blank" rel="noopener noreferrer" title="Abrir Mapa Emocional"
               class="absolute top-3 left-1/2 -translate-x-1/2 glass-card px-3.5 py-2 rounded-full shadow-md flex items-center gap-2 text-xs font-semibold text-syn-cyan hover:scale-105">
              <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
              <span>Mapa Emocional</span>
            </a>

            <a href="https://aurorainterior.base44.app/" target="_blank" rel="noopener noreferrer" title="Abrir Aurora Interior"
               class="absolute bottom-4 left-6 glass-card px-3.5 py-2 rounded-full shadow-md flex items-center gap-2 text-xs font-semibold text-syn-moss hover:scale-105">
              <span class="w-2 h-2 rounded-full bg-syn-gold"></span>
              <span>Aurora Interior</span>
            </a>

            <a href="https://syninstituto.lovable.app/" target="_blank" rel="noopener noreferrer" title="Abrir Portal Terapias & Cursos"
               class="absolute bottom-4 right-4 glass-card px-3.5 py-2 rounded-full shadow-md flex items-center gap-2 text-xs font-semibold text-syn-cyanMid hover:scale-105">
              <span class="w-2 h-2 rounded-full bg-sky-500"></span>
              <span>Terapias & Cursos</span>
            </a>

          </div>
        </div>

      </div>
    </div>
  </main>

  <!-- ===================================================================== -->
  <!-- 3. SEÇÃO MISSÃO, VISÃO E VALORES                                      -->
  <!-- ===================================================================== -->
  <section id="essencia" class="py-20 sm:py-28 bg-syn-sand/60 border-y border-syn-moss/10 relative">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Cabeçalho da Seção -->
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="text-xs uppercase tracking-[0.25em] text-syn-gold font-bold">Fundamentos do Instituto</span>
        <h2 class="font-serif text-3xl sm:text-5xl font-bold text-syn-moss mt-2">
          Nossa Essência, Propósito e Direção
        </h2>
        <p class="text-syn-muted text-sm sm:text-base mt-4 leading-relaxed">
          Cada pesquisa, atendimento e ferramenta digital do Syn Instituto nasce do compromisso de unir rigor experimental e sensibilidade humana.
        </p>
      </div>

      <!-- Cards Missão & Visão -->
      <div class="grid md:grid-cols-2 gap-8 mb-16">
        
        <!-- Card Missão -->
        <div class="glass-card rounded-3xl p-8 sm:p-10 relative overflow-hidden border-t-4 border-t-syn-moss">
          <div class="flex items-center gap-4 mb-5">
            <div class="w-12 h-12 rounded-2xl bg-syn-sageLight text-syn-moss flex items-center justify-center">
              <i data-lucide="sun" class="w-6 h-6"></i>
            </div>
            <div>
              <span class="text-xs uppercase tracking-widest text-syn-gold font-semibold">Razão de Ser</span>
              <h3 class="font-serif text-2xl sm:text-3xl font-bold text-syn-moss">Nossa Missão</h3>
            </div>
          </div>
          <p class="font-serif text-xl sm:text-2xl text-syn-ink leading-relaxed italic">
            “Despertar o espírito e promover a alma, para transformar a existência em bem-estar físico e social, com propósito e longevidade.”
          </p>
        </div>

        <!-- Card Visão -->
        <div class="glass-card rounded-3xl p-8 sm:p-10 relative overflow-hidden border-t-4 border-t-syn-cyan">
          <div class="flex items-center gap-4 mb-5">
            <div class="w-12 h-12 rounded-2xl bg-syn-cyanLight text-syn-cyan flex items-center justify-center">
              <i data-lucide="eye" class="w-6 h-6"></i>
            </div>
            <div>
              <span class="text-xs uppercase tracking-widest text-syn-gold font-semibold">Horizonte Consciente</span>
              <h3 class="font-serif text-2xl sm:text-3xl font-bold text-syn-cyan">Nossa Visão</h3>
            </div>
          </div>
          <p class="font-serif text-xl sm:text-2xl text-syn-ink leading-relaxed italic">
            “Revelamos o poder da energia, motivamos o abandono dos paradigmas do ego, transmutamos o medo em crença da luz, substituímos as ilusões por firmes fundamentos. Despertamos o observador consciente.”
          </p>
        </div>

      </div>

      <!-- Os 8 Valores Interativos -->
      <div class="glass-panel rounded-3xl p-8 sm:p-10 shadow-sm">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8 pb-6 border-b border-syn-moss/10">
          <div>
            <span class="text-xs uppercase tracking-widest text-syn-gold font-bold">8 Emblemas Vivos</span>
            <h3 class="font-serif text-2xl sm:text-3xl font-bold text-syn-moss mt-1">Nossos Valores Fundamentais</h3>
          </div>
          <p class="text-xs sm:text-sm text-syn-muted max-w-md">
            Clique ou toque em cada hexágono para revelar a reflexão que guia nossas práticas e pesquisas.
          </p>
        </div>

        <!-- Grid dos 8 Hexágonos -->
        <div id="values-grid" class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-4 mb-8">
          <!-- Renderizado via JavaScript -->
        </div>

        <!-- Painel de Reflexão do Valor Selecionado -->
        <div id="value-detail-box" class="rounded-2xl bg-gradient-to-r from-syn-moss to-syn-cyan text-white p-6 sm:p-8 transition-all duration-300 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
          <div>
            <div class="flex items-center gap-2 text-syn-gold text-xs uppercase tracking-widest font-semibold mb-1">
              <i data-lucide="gem" class="w-4 h-4"></i>
              <span id="selected-value-tag">Valor em Sintonia</span>
            </div>
            <h4 id="selected-value-title" class="font-serif text-2xl sm:text-3xl font-bold">Harmonia</h4>
            <p id="selected-value-desc" class="text-white/90 text-sm sm:text-base mt-2 max-w-3xl leading-relaxed">
              O equilíbrio dinâmico entre corpo, mente, emoção e espírito — onde cada frequência encontra seu lugar natural na sinfonia da vida.
            </p>
          </div>
          <span class="shrink-0 px-4 py-2 rounded-full bg-white/10 border border-white/20 text-xs font-medium text-syn-goldLight">
            Syn • Princípio #01
          </span>
        </div>
      </div>

    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- 4. SEÇÃO "OS 6 PILARES DA SINFONIA SYN"                               -->
  <!-- ===================================================================== -->
  <section id="pilares" class="py-20 sm:py-28 relative">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <div class="text-center max-w-3xl mx-auto mb-16">
        <span class="text-xs uppercase tracking-[0.25em] text-syn-gold font-bold">Arquitetura do Conhecimento</span>
        <h2 class="font-serif text-3xl sm:text-5xl font-bold text-syn-moss mt-2">
          Os 6 Pilares da Sinfonia Syn
        </h2>
        <p class="text-syn-muted text-sm sm:text-base mt-4 leading-relaxed">
          O prefixo grego <em>Syn</em> (junto, com, em união) estrutura nossa metodologia científica, terapêutica e tecnológica.
        </p>
      </div>

      <div id="pillars-grid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-8">
        <!-- Renderizado via JavaScript -->
      </div>

    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- 5. SEÇÃO "O JARDIM DAS FERRAMENTAS — ECOSSISTEMA INTEGRADO"           -->
  <!-- ===================================================================== -->
  <section id="ecossistema" class="py-20 sm:py-28 bg-gradient-to-b from-syn-sand/70 to-syn-cream border-t border-syn-moss/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-14">
        <div class="max-w-2xl">
          <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-syn-cyanLight text-syn-cyan text-xs font-semibold mb-3">
            <i data-lucide="layers" class="w-3.5 h-3.5"></i>
            <span>Hub Central • syninstituto.com.br</span>
          </div>
          <h2 class="font-serif text-3xl sm:text-5xl font-bold text-syn-moss">
            O Jardim das Ferramentas
          </h2>
          <p class="text-syn-muted text-sm sm:text-base mt-3 leading-relaxed">
            Navegue por todas as soluções digitais do Syn Instituto a partir de um único endereço. Cada portal foi desenhado para uma etapa específica da sua jornada.
          </p>
        </div>

        <!-- Filtros Rápidos da Vitrine -->
        <div id="showcase-filters" class="flex flex-wrap gap-2">
          <!-- Renderizado via JS -->
        </div>
      </div>

      <!-- Grade de Aplicativos do Ecossistema -->
      <div id="ecosystem-grid" class="grid md:grid-cols-2 lg:grid-cols-3 gap-7">
        <!-- Renderizado via JS -->
      </div>

      <!-- Banner de Integração Tecnológica (Supabase + n8n + CRM SYN 360) -->
      <div class="mt-16 glass-panel rounded-3xl p-6 sm:p-8 border border-syn-gold/30 flex flex-col lg:flex-row items-center justify-between gap-6">
        <div class="flex items-start sm:items-center gap-4">
          <div class="w-12 h-12 shrink-0 rounded-2xl bg-syn-moss text-syn-gold flex items-center justify-center shadow-md">
            <i data-lucide="network" class="w-6 h-6"></i>
          </div>
          <div>
            <h3 class="font-serif text-xl sm:text-2xl font-bold text-syn-moss">
              Ecossistema Conectado em Tempo Real
            </h3>
            <p class="text-xs sm:text-sm text-syn-muted mt-1">
              Arquitetura preparada para identidade única (SSO) via <strong>Supabase</strong>, automações inteligentes <strong>n8n</strong> e acompanhamento humanizado no <strong>CRM SYN 360</strong>.
            </p>
          </div>
        </div>
        <button 
          onclick="toggleLivingMenu(true)"
          class="shrink-0 px-6 py-3 rounded-xl bg-syn-cyan text-white text-xs sm:text-sm font-semibold hover:bg-syn-moss transition-colors cursor-pointer flex items-center gap-2"
        >
          <span>Abrir Navegador Vivo</span>
          <i data-lucide="sparkles" class="w-4 h-4 text-syn-gold"></i>
        </button>
      </div>

    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- 7. RODAPÉ INSTITUCIONAL                                               -->
  <!-- ===================================================================== -->
  <footer class="bg-syn-moss text-white pt-16 pb-28 sm:pb-16 border-t border-syn-gold/30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid md:grid-cols-12 gap-10 pb-12 border-b border-white/10">
        
        <div class="md:col-span-5">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-10 h-10 rounded-xl bg-white/10 border border-syn-gold/40 flex items-center justify-center text-syn-gold font-serif font-bold text-lg">
              SYN
            </div>
            <div>
              <p class="font-serif text-xl font-bold tracking-wide">SYN INSTITUTO</p>
              <p class="text-[11px] uppercase tracking-[0.2em] text-syn-gold">Diga Syn para você!</p>
            </div>
          </div>
          <p class="text-sm text-white/75 leading-relaxed max-w-md">
            Syn Instituto de Pesquisas e Soluções — Cachoeiro de Itapemirim, ES.
            Sabedoria, ciência observacional, terapias integrativas e tecnologia a serviço da vida.
          </p>
        </div>

        <div class="md:col-span-4">
          <h4 class="text-xs uppercase tracking-widest text-syn-gold font-bold mb-4">Acesso Rápido ao Ecossistema</h4>
          <ul class="space-y-2.5 text-sm text-white/80">
            <li><a href="https://mapaemocional-me.base44.app/" target="_blank" rel="noopener noreferrer" class="hover:text-syn-gold transition-colors">→ Mapa Emocional (Avaliação)</a></li>
            <li><a href="https://aurorainterior.base44.app/" target="_blank" rel="noopener noreferrer" class="hover:text-syn-gold transition-colors">→ Aurora Interior (Personalizado)</a></li>
            <li><a href="https://syninstituto.lovable.app/" target="_blank" rel="noopener noreferrer" class="hover:text-syn-gold transition-colors">→ Portal Terapias & Cursos</a></li>
            <li><a href="https://jucelio.base44.app/" target="_blank" rel="noopener noreferrer" class="hover:text-syn-gold transition-colors">→ Jucélio Brito — Pesquisador & Autor</a></li>
          </ul>
        </div>

        <div class="md:col-span-3">
          <h4 class="text-xs uppercase tracking-widest text-syn-gold font-bold mb-4">Operação & Gestão</h4>
          <p class="text-xs text-white/70 mb-4 leading-relaxed">
            Área integrada de atendimento terapêutico e inteligência de relacionamento.
          </p>
          <a 
            href="https://syninstituto.base44.app/" 
            target="_blank" 
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white/10 hover:bg-syn-gold hover:text-syn-moss text-xs font-semibold border border-white/15 transition-all"
          >
            <i data-lucide="shield-check" class="w-4 h-4"></i>
            <span>Acesso CRM SYN 360 & Gestão</span>
          </a>
        </div>

      </div>

      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-white/60">
        <p>© 2026 Syn Instituto de Pesquisas e Soluções • Todos os direitos reservados.</p>
        <p class="text-syn-gold/90 font-medium">syninstituto.com.br • Jardim de Entrada Oficial</p>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- 6. MENU VIVO FLUTUANTE E INTERATIVO (ORBE + PAINEL GLASSMORPHISM)     -->
  <!-- ===================================================================== -->
  
  <!-- Backdrop quando o menu está aberto -->
  <div 
    id="living-menu-backdrop" 
    onclick="toggleLivingMenu(false)"
    class="fixed inset-0 bg-syn-ink/35 backdrop-blur-xs z-40 hidden opacity-0 transition-opacity duration-300"
  ></div>

  <!-- Painel Flutuante Translúcido -->
  <aside 
    id="living-menu-panel"
    aria-label="Menu Vivo do Ecossistema Syn"
    class="fixed bottom-24 right-4 left-4 sm:left-auto sm:right-6 sm:w-[440px] max-h-[80vh] flex flex-col glass-panel rounded-3xl shadow-2xl z-50 hidden transform translate-y-4 opacity-0 transition-all duration-300 overflow-hidden"
  >
    <!-- Cabeçalho do Menu Vivo -->
    <div class="p-5 bg-gradient-to-r from-syn-moss to-syn-cyan text-white shrink-0">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-white/15 border border-syn-gold/40 flex items-center justify-center">
            <i data-lucide="orbit" class="w-5 h-5 text-syn-gold"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h3 class="font-serif text-xl font-bold leading-none">Ecossistema Syn</h3>
              <span class="px-2 py-0.5 rounded-full bg-emerald-400/20 text-emerald-200 text-[10px] font-semibold border border-emerald-300/30">
                Vivo
              </span>
            </div>
            <p class="text-[11px] text-white/80 mt-1">Navegação unificada • Base44 & Lovable</p>
          </div>
        </div>
        <button 
          onclick="toggleLivingMenu(false)" 
          aria-label="Fechar menu vivo"
          class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white transition-colors cursor-pointer"
        >
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <!-- Barra de Busca Rápida -->
      <div class="mt-4 relative">
        <i data-lucide="search" class="w-4 h-4 text-white/60 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
        <input 
          id="living-menu-search"
          type="text" 
          oninput="filterLivingMenu()"
          placeholder="Buscar ferramenta, terapia, avaliação..." 
          class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-white/12 border border-white/20 text-white placeholder-white/60 text-xs focus:outline-none focus:bg-white/20 focus:border-syn-gold"
        />
      </div>
    </div>

    <!-- Abas de Filtro por Intenção -->
    <div id="living-menu-tabs" class="px-4 py-2.5 bg-syn-sand/90 border-b border-syn-moss/10 flex items-center gap-1.5 overflow-x-auto shrink-0">
      <!-- Renderizado via JS -->
    </div>

    <!-- Lista Interativa de Aplicativos -->
    <div id="living-menu-list" class="p-4 space-y-2.5 overflow-y-auto flex-1">
      <!-- Renderizado via JS -->
    </div>

    <!-- Rodapé Técnico do Menu Vivo (SSO Supabase + n8n) -->
    <div class="px-5 py-3 bg-syn-cream border-t border-syn-moss/10 flex items-center justify-between text-[11px] text-syn-muted shrink-0">
      <div class="flex items-center gap-2">
        <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
        <span>Hub pronto para SSO Supabase + n8n</span>
      </div>
      <span class="font-semibold text-syn-moss">SYN 360°</span>
    </div>
  </aside>

  <!-- Orbe Vivo Flutuante (Botão de Acionamento) -->
  <div class="fixed bottom-5 right-5 sm:bottom-6 sm:right-6 z-50">
    <div class="relative flex items-center justify-center">
      <!-- Anel de Respiração -->
      <span class="absolute inset-0 rounded-full bg-syn-gold/40 animate-pulse-ring pointer-events-none"></span>
      
      <button 
        id="living-orb-btn"
        onclick="toggleLivingMenu()"
        aria-label="Abrir Menu Vivo Ecossistema Syn"
        class="relative flex items-center gap-3 pl-3.5 pr-5 py-3 rounded-full bg-gradient-to-r from-syn-moss via-syn-cyan to-syn-moss text-white shadow-2xl border border-syn-gold/50 animate-breathe cursor-pointer group"
      >
        <!-- Ícone Hexagonal Giratório -->
        <div class="w-9 h-9 rounded-full bg-white/15 flex items-center justify-center border border-syn-gold/40 group-hover:rotate-90 transition-transform duration-500">
          <svg viewBox="0 0 24 24" class="w-5 h-5 text-syn-gold" fill="none" stroke="currentColor" stroke-width="2">
            <polygon points="12,2 21,7 21,17 12,22 3,17 3,7" />
            <circle cx="12" cy="12" r="2.5" fill="currentColor" />
          </svg>
        </div>
        <div class="text-left">
          <span class="block text-xs font-bold tracking-wide leading-none">Ecossistema Syn</span>
          <span class="block text-[10px] text-syn-goldLight/90 mt-0.5">Menu Vivo • 6 Apps</span>
        </div>
      </button>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MODAL DE DETALHES / PORTAL DE TRANSIÇÃO SYN                           -->
  <!-- ===================================================================== -->
  <div 
    id="portal-modal" 
    class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-syn-ink/50 backdrop-blur-sm"
    onclick="if(event.target === this) closePortalModal()"
  >
    <div class="glass-panel bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-syn-gold/40 relative animate-float-slow" style="animation: none;">
      <button 
        onclick="closePortalModal()" 
        aria-label="Fechar modal"
        class="absolute top-5 right-5 p-2 rounded-full bg-syn-sand text-syn-muted hover:text-syn-moss transition-colors cursor-pointer"
      >
        <i data-lucide="x" class="w-4 h-4"></i>
      </button>

      <div id="modal-badge" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-syn-sageLight text-syn-moss text-xs font-semibold mb-4">
        Portal de Acesso Syn
      </div>

      <h3 id="modal-title" class="font-serif text-3xl font-bold text-syn-moss">Título do App</h3>
      <p id="modal-subtitle" class="text-xs uppercase tracking-widest text-syn-gold font-semibold mt-1">Subtítulo</p>
      
      <p id="modal-description" class="text-sm text-syn-muted leading-relaxed mt-4">
        Descrição detalhada da ferramenta.
      </p>

      <div class="mt-5 p-4 rounded-2xl bg-syn-sand/80 border border-syn-moss/10 space-y-2 text-xs">
        <div class="flex items-center justify-between">
          <span class="text-syn-muted">Plataforma Atual:</span>
          <span id="modal-platform" class="font-semibold text-syn-ink">Base44</span>
        </div>
        <div class="flex items-center justify-between">
          <span class="text-syn-muted">Intenção na Jornada:</span>
          <span id="modal-category" class="font-semibold text-syn-cyan">Avaliação & Produtos</span>
        </div>
        <div class="flex items-center justify-between">
          <span class="text-syn-muted">Status de Conexão:</span>
          <span id="modal-status" class="font-semibold text-emerald-700">● Ativo no Ecossistema</span>
        </div>
      </div>

      <div id="modal-actions" class="mt-6 flex flex-col sm:flex-row gap-3">
        <!-- Botões injetados via JS -->
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT: DADOS DO ECOSSISTEMA, INTERATIVIDADE E MENU VIVO          -->
  <!-- ===================================================================== -->
  <script>
    // 1. DADOS DOS 8 VALORES FUNDAMENTAIS
    const synValues = [
      {
        name: 'Harmonia',
        code: '01',
        reflection: 'O equilíbrio dinâmico entre corpo, mente, emoção e espírito — onde cada frequência encontra seu lugar natural na sinfonia da vida.'
      },
      {
        name: 'Sabedoria',
        code: '02',
        reflection: 'O conhecimento validado pela experiência consciente, pela observação serena e pela aplicação prática em favor da vida.'
      },
      {
        name: 'Resultado',
        code: '03',
        reflection: 'Transformação real, mensurável e palpável no bem-estar físico, emocional e social de cada pessoa atendida.'
      },
      {
        name: 'Evolução',
        code: '04',
        reflection: 'O movimento contínuo de expansão da consciência, superando limites antigos em direção a novos patamares de clareza.'
      },
      {
        name: 'Metamorfose',
        code: '05',
        reflection: 'A coragem de abandonar velhos casulos e paradigmas do ego para renascer em uma expressão mais autêntica e luminosa.'
      },
      {
        name: 'Cura',
        code: '06',
        reflection: 'A restauração da integridade original do ser, rearmonizando campos emocionais, energéticos e fisiológicos.'
      },
      {
        name: 'Liberdade',
        code: '07',
        reflection: 'A autonomia interior que nasce quando o medo é transmutado em lucidez e o observador consciente assume o leme.'
      },
      {
        name: 'Unificação',
        code: '08',
        reflection: 'A compreensão de que ciência e espiritualidade, indivíduo e todo, razão e intuição cooperam em uma mesma unidade.'
      }
    ];

    // 2. DADOS DOS 6 PILARES DA SINFONIA SYN
    const synPillars = [
      {
        title: 'Sincronicidade',
        subtitle: 'O Tecido do Espaço-Movimento',
        icon: 'sparkles',
        accent: 'text-syn-gold',
        bg: 'bg-syn-goldLight',
        description: 'O tecido sutil do espaço-movimento que entrelaça eventos, encontros e significados, revelando que tudo e todos estão conectados.'
      },
      {
        title: 'Simplicidade',
        subtitle: 'O Grau Máximo de Sofisticação',
        icon: 'feather',
        accent: 'text-syn-moss',
        bg: 'bg-syn-sageLight',
        description: 'A pureza na essência. Remover o excesso e o ruído para revelar soluções diretas, naturais e profundamente eficazes.'
      },
      {
        title: 'Sintonia',
        subtitle: 'Conexão Efetiva e Ressonância',
        icon: 'radio',
        accent: 'text-syn-cyan',
        bg: 'bg-syn-cyanLight',
        description: 'A frequência compartilhada que une emissor e receptor, permitindo escuta verdadeira, empatia terapêutica e alinhamento.'
      },
      {
        title: 'Simbiose',
        subtitle: 'Cooperação que Gera Valor',
        icon: 'sprout',
        accent: 'text-syn-sage',
        bg: 'bg-syn-sageLight',
        description: 'A relação mutuamente benéfica onde pessoas, saberes e ferramentas cooperam para construir um ecossistema vivo e evoluído.'
      },
      {
        title: 'Sinapse',
        subtitle: 'Neuroquímica do Bem-Estar',
        icon: 'brain-circuit',
        accent: 'text-syn-cyanMid',
        bg: 'bg-syn-cyanLight',
        description: 'Dopamina, oxitocina, serotonina e noradrenalina orquestrando alegria, vínculo, gratidão, foco e vitalidade.'
      },
      {
        title: 'Sinergia',
        subtitle: 'O Todo Maior que as Partes',
        icon: 'orbit',
        accent: 'text-syn-gold',
        bg: 'bg-syn-goldLight',
        description: 'A união harmônica das energias, talentos e tecnologias cuja força resultante supera exponencialmente a soma individual.'
      }
    ];

    // 3. DADOS DOS APLICATIVOS DO ECOSSISTEMA (BASE44 & LOVABLE)
    const synApps = [
      {
        id: 'mapa-emocional',
        name: 'Mapa Emocional',
        tag: 'Produto & Avaliação • Base44',
        category: 'Avaliação & Produtos',
        platform: 'Base44',
        url: 'https://mapaemocional-me.base44.app/',
        status: 'Ativo',
        icon: 'compass',
        color: 'from-syn-cyan to-syn-cyanMid',
        shortDesc: 'Diagnóstico inteligente do seu estado emocional e vibracional com leitura personalizada.',
        fullDesc: 'Ferramenta interativa de mapeamento e avaliação emocional desenvolvida para identificar padrões internos, bloqueios e caminhos práticos de reequilíbrio.'
      },
      {
        id: 'aurora-interior',
        name: 'Aurora Interior',
        tag: 'Produto Personalizado • Base44',
        category: 'Avaliação & Produtos',
        platform: 'Base44',
        url: 'https://aurorainterior.base44.app/',
        status: 'Ativo',
        icon: 'sunrise',
        color: 'from-syn-gold to-amber-600',
        shortDesc: 'Experiência personalizada de despertar interior e harmonização sob medida.',
        fullDesc: 'Solução personalizada criada para conduzir cada pessoa em uma jornada individualizada de autoconhecimento, clareza e elevação de vitalidade.'
      },
      {
        id: 'portal-cursos',
        name: 'Portal Syn Instituto & Cursos',
        tag: 'Terapias & Cursos • Lovable',
        category: 'Terapias & Cursos',
        platform: 'Lovable',
        url: 'https://syninstituto.lovable.app/',
        status: 'Ativo',
        icon: 'graduation-cap',
        color: 'from-syn-moss to-syn-sage',
        shortDesc: 'Formações, jornadas terapêuticas, vivências e conteúdos educativos do Instituto.',
        fullDesc: 'Ambiente dedicado às terapias integrativas, cursos livres, formações e programas de desenvolvimento humano conduzidos pelo Syn Instituto.'
      },
      {
        id: 'jucelio-brito',
        name: 'Jucélio Brito — Pesquisador & Autor',
        tag: 'Quem é Jucélio • Base44',
        category: 'Pesquisa & Autor',
        platform: 'Base44',
        url: 'https://jucelio.base44.app/',
        status: 'Ativo',
        icon: 'book-open',
        color: 'from-syn-cyan to-syn-moss',
        shortDesc: 'Trajetória, livros publicados, pesquisas experimentais e artigos do fundador.',
        fullDesc: 'Conheça a história, as obras literárias, as linhas de pesquisa observacional e a atuação terapêutica de Jucélio Brito.'
      },
      {
        id: 'gestao-crm',
        name: 'Gestão, Atendimento & CRM SYN 360',
        tag: 'Operação & CRM • Base44',
        category: 'Gestão & CRM',
        platform: 'Base44',
        url: 'https://syninstituto.base44.app/',
        status: 'Ativo',
        icon: 'layout-dashboard',
        color: 'from-slate-700 to-syn-cyan',
        shortDesc: 'Central operacional de atendimento, agendamentos e relacionamento integrado SYN 360.',
        fullDesc: 'Plataforma de gestão institucional e atendimento conectada ao CRM SYN 360 para acompanhamento contínuo e humanizado da jornada de cada cliente.'
      },
      {
        id: 'novos-modulos',
        name: 'Novos Módulos em Expansão',
        tag: 'Em Breve • Ecossistema Syn',
        category: 'Avaliação & Produtos',
        platform: 'Ecossistema Syn (Em Desenvolvimento)',
        url: null,
        status: 'Em Breve',
        icon: 'sparkles',
        color: 'from-syn-sage to-syn-gold',
        shortDesc: 'Arca AI, Mapa Cosmoético e Evolua — novas inteligências integradas ao Hub.',
        fullDesc: 'Próxima geração de ferramentas do Syn Instituto em fase final de desenvolvimento: Arca AI (mentoria inteligente), Mapa Cosmoético e plataforma Evolua.'
      }
    ];

    const categories = [
      'Todos',
      'Avaliação & Produtos',
      'Terapias & Cursos',
      'Pesquisa & Autor',
      'Gestão & CRM'
    ];

    let activeCategory = 'Todos';
    let isLivingMenuOpen = false;

    // =====================================================================
    // RENDERIZAÇÃO DOS 8 VALORES
    // =====================================================================
    function renderValues() {
      const grid = document.getElementById('values-grid');
      if (!grid) return;

      grid.innerHTML = synValues.map((val, idx) => `
        <button 
          onclick="selectValue(${idx})"
          onmouseenter="selectValue(${idx})"
          id="value-btn-${idx}"
          class="group flex flex-col items-center justify-center p-3 rounded-2xl transition-all duration-300 cursor-pointer focus:outline-none ${idx === 0 ? 'bg-syn-sageLight ring-2 ring-syn-gold' : 'hover:bg-syn-sageLight/50'}"
        >
          <div class="w-14 h-16 hex-badge flex items-center justify-center mb-2 transition-transform duration-300 group-hover:scale-110 ${idx === 0 ? 'bg-syn-moss text-syn-gold' : 'bg-white text-syn-moss border border-syn-moss/20 shadow-xs'}">
            <span class="font-serif font-bold text-sm">${val.code}</span>
          </div>
          <span class="text-xs font-semibold text-syn-ink group-hover:text-syn-moss text-center">${val.name}</span>
        </button>
      `).join('');
    }

    function selectValue(index) {
      const val = synValues[index];
      if (!val) return;

      document.getElementById('selected-value-title').textContent = val.name;
      document.getElementById('selected-value-desc').textContent = val.reflection;
      document.querySelector('#value-detail-box span.shrink-0').textContent = `Syn • Princípio #${val.code}`;

      synValues.forEach((_, idx) => {
        const btn = document.getElementById(`value-btn-${idx}`);
        const hex = btn.querySelector('.hex-badge');
        if (idx === index) {
          btn.className = 'group flex flex-col items-center justify-center p-3 rounded-2xl transition-all duration-300 cursor-pointer focus:outline-none bg-syn-sageLight ring-2 ring-syn-gold';
          hex.className = 'w-14 h-16 hex-badge flex items-center justify-center mb-2 transition-transform duration-300 group-hover:scale-110 bg-syn-moss text-syn-gold';
        } else {
          btn.className = 'group flex flex-col items-center justify-center p-3 rounded-2xl transition-all duration-300 cursor-pointer focus:outline-none hover:bg-syn-sageLight/50';
          hex.className = 'w-14 h-16 hex-badge flex items-center justify-center mb-2 transition-transform duration-300 group-hover:scale-110 bg-white text-syn-moss shadow-xs';
        }
      });
    }

    // =====================================================================
    // RENDERIZAÇÃO DOS 6 PILARES
    // =====================================================================
    function renderPillars() {
      const grid = document.getElementById('pillars-grid');
      if (!grid) return;

      grid.innerHTML = synPillars.map((pillar, index) => `
        <article class="glass-card rounded-3xl p-7 sm:p-8 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-6">
              <div class="w-12 h-12 rounded-2xl ${pillar.bg} ${pillar.accent} flex items-center justify-center">
                <i data-lucide="${pillar.icon}" class="w-6 h-6"></i>
              </div>
              <span class="font-serif text-2xl font-bold text-syn-moss/20">0${index + 1}</span>
            </div>
            <h3 class="font-serif text-2xl sm:text-3xl font-bold text-syn-moss">${pillar.title}</h3>
            <p class="text-xs uppercase tracking-wider text-syn-gold font-semibold mt-1">${pillar.subtitle}</p>
            <p class="text-sm text-syn-muted leading-relaxed mt-4">${pillar.description}</p>
          </div>
          <div class="mt-6 pt-4 border-t border-syn-moss/10 flex items-center gap-2 text-xs font-medium text-syn-cyan">
            <span class="w-1.5 h-1.5 rounded-full bg-syn-gold"></span>
            <span>Pilar da Sinfonia Syn</span>
          </div>
        </article>
      `).join('');
    }

    // =====================================================================
    // RENDERIZAÇÃO DA VITRINE DO ECOSSISTEMA (SEÇÃO 5)
    // =====================================================================
    function renderShowcaseFilters() {
      const container = document.getElementById('showcase-filters');
      if (!container) return;

      container.innerHTML = categories.map(cat => `
        <button 
          onclick="setEcosystemCategory('${cat}')"
          class="px-4 py-2 rounded-full text-xs font-semibold transition-all cursor-pointer ${
            activeCategory === cat 
              ? 'bg-syn-moss text-white shadow-sm' 
              : 'bg-white text-syn-muted border border-syn-moss/15 hover:border-syn-gold hover:text-syn-moss'
          }"
        >
          ${cat}
        </button>
      `).join('');
    }

    function renderEcosystemGrid() {
      const grid = document.getElementById('ecosystem-grid');
      if (!grid) return;

      const filtered = activeCategory === 'Todos' 
        ? synApps 
        : synApps.filter(app => app.category === activeCategory);

      grid.innerHTML = filtered.map(app => {
        const isComingSoon = !app.url;
        return `
          <div class="glass-card rounded-3xl p-7 flex flex-col justify-between group">
            <div>
              <div class="flex items-start justify-between gap-3 mb-5">
                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br ${app.color} text-white flex items-center justify-center shadow-md group-hover:scale-105 transition-transform">
                  <i data-lucide="${app.icon}" class="w-6 h-6"></i>
                </div>
                <span class="px-3 py-1 rounded-full text-[11px] font-semibold ${
                  isComingSoon 
                    ? 'bg-syn-goldLight text-syn-moss border border-syn-gold/30' 
                    : 'bg-syn-sageLight text-syn-moss'
                }">
                  ${app.tag}
                </span>
              </div>

              <h3 class="font-serif text-2xl font-bold text-syn-moss group-hover:text-syn-cyan transition-colors">
                ${app.name}
              </h3>
              <p class="text-sm text-syn-muted leading-relaxed mt-2.5">
                ${app.shortDesc}
              </p>
            </div>

            <div class="mt-7 pt-4 border-t border-syn-moss/10 flex items-center justify-between gap-3">
              <button 
                onclick="openPortalModal('${app.id}')"
                class="text-xs font-semibold text-syn-muted hover:text-syn-moss transition-colors cursor-pointer"
              >
                Detalhes do Portal
              </button>

              ${
                isComingSoon
                  ? `<span class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-syn-sand text-syn-muted text-xs font-semibold">
                       <i data-lucide="clock" class="w-3.5 h-3.5 text-syn-gold"></i>
                       <span>Em Expansão</span>
                     </span>`
                  : `<a href="${app.url}" target="_blank" rel="noopener noreferrer"
                       class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl bg-syn-moss text-white hover:bg-syn-cyan text-xs font-semibold shadow-xs transition-all">
                       <span>Acessar App</span>
                       <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-syn-gold"></i>
                     </a>`
              }
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons();
    }

    function setEcosystemCategory(category) {
      activeCategory = category;
      renderShowcaseFilters();
      renderEcosystemGrid();
      renderLivingMenuTabs();
      filterLivingMenu();
    }

    // =====================================================================
    // MENU VIVO FLUTUANTE (LÓGICA E RENDERIZAÇÃO)
    // =====================================================================
    function toggleLivingMenu(forceState) {
      const panel = document.getElementById('living-menu-panel');
      const backdrop = document.getElementById('living-menu-backdrop');
      
      isLivingMenuOpen = typeof forceState === 'boolean' ? forceState : !isLivingMenuOpen;

      if (isLivingMenuOpen) {
        backdrop.classList.remove('hidden');
        panel.classList.remove('hidden');
        // Pequeno delay para disparar a transição CSS
        requestAnimationFrame(() => {
          backdrop.classList.remove('opacity-0');
          panel.classList.remove('opacity-0', 'translate-y-4');
        });
        renderLivingMenuTabs();
        filterLivingMenu();
      } else {
        backdrop.classList.add('opacity-0');
        panel.classList.add('opacity-0', 'translate-y-4');
        setTimeout(() => {
          backdrop.classList.add('hidden');
          panel.classList.add('hidden');
        }, 280);
      }
    }

    function renderLivingMenuTabs() {
      const tabsContainer = document.getElementById('living-menu-tabs');
      if (!tabsContainer) return;

      tabsContainer.innerHTML = categories.map(cat => `
        <button 
          onclick="setEcosystemCategory('${cat}')"
          class="shrink-0 px-3 py-1.5 rounded-lg text-[11px] font-semibold transition-all cursor-pointer ${
            activeCategory === cat 
              ? 'bg-syn-moss text-white' 
              : 'bg-white/80 text-syn-muted hover:text-syn-moss'
          }"
        >
          ${cat}
        </button>
      `).join('');
    }

    function filterLivingMenu() {
      const listContainer = document.getElementById('living-menu-list');
      const searchInput = document.getElementById('living-menu-search');
      if (!listContainer) return;

      const query = (searchInput?.value || '').toLowerCase().trim();

      const filtered = synApps.filter(app => {
        const matchesCat = activeCategory === 'Todos' || app.category === activeCategory;
        const matchesQuery = !query || 
          app.name.toLowerCase().includes(query) || 
          app.shortDesc.toLowerCase().includes(query) || 
          app.tag.toLowerCase().includes(query);
        return matchesCat && matchesQuery;
      });

      if (filtered.length === 0) {
        listContainer.innerHTML = `
          <div class="text-center py-8 px-4">
            <p class="font-serif text-lg text-syn-moss font-semibold">Nenhuma ferramenta encontrada</p>
            <p class="text-xs text-syn-muted mt-1">Tente buscar por outro termo ou selecione a aba "Todos".</p>
          </div>
        `;
        return;
      }

      listContainer.innerHTML = filtered.map(app => {
        const isComingSoon = !app.url;
        return `
          <div class="p-3.5 rounded-2xl bg-white/90 hover:bg-white border border-syn-moss/10 hover:border-syn-gold/50 transition-all shadow-2xs flex items-center justify-between gap-3 group">
            <div class="flex items-center gap-3 min-w-0">
              <div class="w-10 h-10 shrink-0 rounded-xl bg-gradient-to-br ${app.color} text-white flex items-center justify-center shadow-xs">
                <i data-lucide="${app.icon}" class="w-5 h-5"></i>
              </div>
              <div class="min-w-0">
                <div class="flex items-center gap-2">
                  <h4 class="text-sm font-bold text-syn-ink truncate group-hover:text-syn-moss">${app.name}</h4>
                  <span class="shrink-0 inline-flex items-center gap-1 text-[10px] font-semibold ${isComingSoon ? 'text-amber-700' : 'text-emerald-700'}">
                    <span class="w-1.5 h-1.5 rounded-full ${isComingSoon ? 'bg-amber-500' : 'bg-emerald-500'}"></span>
                    ${app.status}
                  </span>
                </div>
                <p class="text-[11px] text-syn-muted truncate mt-0.5">${app.shortDesc}</p>
              </div>
            </div>

            <div class="flex items-center gap-1.5 shrink-0">
              <button 
                onclick="openPortalModal('${app.id}')"
                title="Ver detalhes"
                class="p-2 rounded-xl bg-syn-sand hover:bg-syn-sageLight text-syn-moss transition-colors cursor-pointer"
              >
                <i data-lucide="info" class="w-4 h-4"></i>
              </button>

              ${
                isComingSoon
                  ? `<span class="px-2.5 py-2 rounded-xl bg-syn-goldLight text-syn-moss text-[11px] font-semibold">Em breve</span>`
                  : `<a href="${app.url}" target="_blank" rel="noopener noreferrer"
                       title="Abrir ${app.name}"
                       class="p-2 rounded-xl bg-syn-moss hover:bg-syn-cyan text-white transition-colors">
                       <i data-lucide="external-link" class="w-4 h-4"></i>
                     </a>`
              }
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons();
    }

    // =====================================================================
    // MODAL DE DETALHES (PORTAL DE TRANSIÇÃO SYN)
    // =====================================================================
    function openPortalModal(appId) {
      const app = synApps.find(item => item.id === appId);
      if (!app) return;

      document.getElementById('modal-badge').textContent = app.tag;
      document.getElementById('modal-title').textContent = app.name;
      document.getElementById('modal-subtitle').textContent = `Syn Instituto • ${app.category}`;
      document.getElementById('modal-description').textContent = app.fullDesc;
      document.getElementById('modal-platform').textContent = app.platform;
      document.getElementById('modal-category').textContent = app.category;
      
      const statusEl = document.getElementById('modal-status');
      statusEl.textContent = app.url ? '● Ativo no Ecossistema' : '◐ Módulo em Desenvolvimento';
      statusEl.className = app.url ? 'font-semibold text-emerald-700' : 'font-semibold text-amber-700';

      const actionsEl = document.getElementById('modal-actions');
      if (app.url) {
        actionsEl.innerHTML = `
          <a href="${app.url}" target="_blank" rel="noopener noreferrer"
             class="flex-1 inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-syn-moss hover:bg-syn-cyan text-white text-sm font-semibold transition-colors shadow-md">
            <span>Acessar Ferramenta Agora</span>
            <i data-lucide="arrow-up-right" class="w-4 h-4 text-syn-gold"></i>
          </a>
          <button onclick="closePortalModal()"
             class="px-5 py-3 rounded-xl bg-syn-sand hover:bg-syn-sageLight text-syn-ink text-sm font-medium transition-colors cursor-pointer">
            Voltar ao Jardim
          </button>
        `;
      } else {
        actionsEl.innerHTML = `
          <button onclick="closePortalModal()"
             class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-syn-moss text-white text-sm font-semibold cursor-pointer">
            <span>Continuar Explorando o Jardim</span>
          </button>
        `;
      }

      const modal = document.getElementById('portal-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function closePortalModal() {
      const modal = document.getElementById('portal-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =====================================================================
    // NAVEGAÇÃO MOBILE & INICIALIZAÇÃO
    // =====================================================================
    function toggleMobileNav() {
      const drawer = document.getElementById('mobile-nav-drawer');
      drawer.classList.toggle('hidden');
    }

    // Fechar Menu Vivo ou Modal com tecla ESC
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closePortalModal();
        if (isLivingMenuOpen) toggleLivingMenu(false);
      }
    });

    // Inicializar componentes ao carregar
    window.addEventListener('DOMContentLoaded', () => {
      renderValues();
      renderPillars();
      renderShowcaseFilters();
      renderEcosystemGrid();
      renderLivingMenuTabs();
      filterLivingMenu();
      lucide.createIcons();
    });
  </script>
</body>
</html>
