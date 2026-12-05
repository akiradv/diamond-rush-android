# \# 💎 Diamond Rush (Android 4.0 ao Android 16) — Compatibilidade \& Fix 60 FPS

# 

# !\[Android](https://img.shields.io/badge/Android-4.0.3%20até%2016%20(API%2015--36)-3DDC84?logo=android\&logoColor=white)

# !\[FPS](https://img.shields.io/badge/Framerate-60%20FPS%20Original-blue)

# !\[ABIs](https://img.shields.io/badge/ABIs-arm64--v8a%20%7C%20armeabi--v7a%20%7C%20x86\_\_64-orange)

# 

# Versão de preservação do clássico \*\*Diamond Rush\*\* (`com.gdx.diamondrush` v1.1 — port LibGDX do clássico de J2ME da Gameloft), atualizada exclusivamente na camada de sistema e motor gráfico para \*\*instalar e rodar perfeitamente em celulares modernos (Android 14, 15 e Android 16)\*\* e em telas de \*\*90 Hz / 120 Hz / 144 Hz\*\*, \*\*sem alterar nada da jogabilidade, fases, gráficos, áudios ou física original\*\*.

# 

# \---

# 

# \##  Download

# Baixe o APK pronto para instalar na aba \*\*\[Releases](akiradv/diamond-rush-android/releases)\*\* deste repositório (ou diretamente nos arquivos do projeto):

# 

# \- \*\*Arquivo:\*\* `Diamond\_Rush\_1.1\_Android16.apk`

# \- \*\*Tamanho:\*\* `6,27 MiB` (`6.578.071` bytes)

# \- \*\*SHA-256:\*\* `ac2a6a770111984e07d1d4dfc905346dbce115dfce9540f9c8520363cb19818b`

# 

# > \*\*Nota de instalação:\*\*

# > 1. Caso você já tenha outra versão do `Diamond Rush` instalada no aparelho, \*\*desinstale a antiga primeiro\*\* para evitar conflito de assinatura.

# > 2. Caso o Google Play Protect exiba aviso por ser um APK assinado fora da Play Store, toque em \*\*"Mais detalhes" → "Instalar assim mesmo"\*\*.

# 

# \---

# 

# \## 🛠️ O que foi corrigido nesta versão?

# 

# O APK original de 2017 (`targetSdkVersion 23`) não instala mais em celulares atuais e apresentava falhas graves e velocidade acelerada em aparelhos modernos. Esta build resolve todos esses problemas mantendo o jogo 100% fiel ao original:

# 

# 1\. \*\*Desbloqueio de instalação no Android 14, 15 e 16 (`INSTALL\_FAILED\_DEPRECATED\_SDK\_VERSION`)\*\*

# &#x20;  - Atualizado o `targetSdkVersion` de `23` para `25` (piso exigido pelo instalador a partir do Android 14+), mantendo `minSdkVersion 15` (Android 4.0.3+) sem ativar restrições que quebram engines antigas.

# &#x20;  - Adicionado `android:exported` explícito em todas as `Activities`, `Services` e `Receivers` com `intent-filter` no `AndroidManifest.xml`.

# 

# 2\. \*\*Velocidade e física autênticas em telas de 90 Hz, 120 Hz e 144 Hz (Trava de 60 FPS)\*\*

# &#x20;  - No port original em LibGDX `1.9.6`, a lógica do jogo avançava a cada ciclo de `VSYNC` da tela. Em celulares modernos com telas de 90 Hz, 120 Hz ou 144 Hz, o personagem, inimigos, pedras e armadilhas ficavam com o dobro da velocidade.

# &#x20;  - Adicionado um sincronizador de quadros por nanossegundos (`16.666.667 ns` = \*\*60,0 FPS exatos\*\*) diretamente em `AndroidGraphics.onDrawFrame` (camada do LibGDX), mantendo o ritmo idêntico aos celulares de 60 Hz da época e preservando 100% do código original do jogo (`com.gdxgame.c.\*` intacto bit a bit).

# 

# 3\. \*\*Correção de fechamento sozinho (`SecurityException` no Android 14+ / 16)\*\*

# &#x20;  - O SDK legado embutido no APK tentava carregar código dinâmico via `DexClassLoader` em arquivo gravável, o que causa crash imediato no Android 14, 15 e 16 (política \*W^X / Read-Only DCL\*). Adicionado `File.setReadOnly()` antes do carregamento e proteção contra `SecurityException`.

# 

# 4\. \*\*Compatibilidade gráfica OpenGL ES 2.0 (`EGLConfig` em GPUs modernas)\*\*

# &#x20;  - Ajustados `GdxEglConfigChooser` e `GLSurfaceView20$ConfigChooser` (que originalmente buscavam `RGB565` estrito) com fallback seguro para `RGB888`, evitando crash de inicialização OpenGL em GPUs Adreno, Mali e Xclipse recentes.

# 

# 5\. \*\*Proteção contra SDKs obsoletos de 2016 (Offline / Sem Google Play Games antigo)\*\*

# &#x20;  - Inicialização da tela do jogo (`setContentView`) priorizada antes de serviços externos e adição de blindagem (`try/catch` e verificações de nulo) ao redor das chamadas antigas de anúncios/serviços de 2016, impedindo que falhas de rede ou ausência de APIs descontinuadas fechem o jogo.

# 

# 6\. \*\*Suporte completo de arquiteturas (32 bits, 64 bits, páginas de 16 KB e Emuladores)\*\*

# &#x20;  - Mantidas todas as bibliotecas nativas originais (`arm64-v8a`, `armeabi-v7a`, `armeabi`, `x86\_64`, `x86`), com `libgdx.so` alinhada em `64 KB` (`0x10000`), `extractNativeLibs="true"`, alinhamento `zipalign -p 4` e assinatura tripla \*\*`v1 + v2 + v3`\*\*.

# 

# \---

# 

# \## 📱 Compatibilidade

# 

# | Item | Detalhes |

# | :--- | :--- |

# | \*\*Pacote\*\* | `com.gdx.diamondrush` |

# | \*\*Versão Base\*\* | `1.1` (`versionCode 2`) |

# | \*\*Versões do Android\*\* | \*\*Android 4.0.3 (API 15)\*\* até \*\*Android 16 (API 36)\*\* |

# | \*\*Processadores (ABIs)\*\* | `arm64-v8a` (64 bits modernos), `armeabi-v7a` / `armeabi` (32 bits), `x86` / `x86\_64` (PC / Emuladores) |

# | \*\*Telas suportadas\*\* | 60 Hz, 90 Hz, 120 Hz, 144 Hz e 165 Hz (sempre na velocidade original de 60 FPS) |

# | \*\*Assinatura\*\* | APK Signature Scheme `v1` (JAR) + `v2` + `v3` |

# 

# \---

# 

# \## 🔍 Verificação de Integridade (Checksums)

# 

# \- \*\*APK Original (Base intocada v1.1):\*\*

# &#x20; - Tamanho: `6.569.105` bytes

# &#x20; - SHA-256: `fd2fa9f38417dbde28374e07c1665dc452b75f8b3e40727f15af8957cf71e844`

# \- \*\*APK Atualizado (`Diamond\_Rush\_1.1\_Android16.apk`):\*\*

# &#x20; - Tamanho: `6.578.071` bytes

# &#x20; - SHA-256: `ac2a6a770111984e07d1d4dfc905346dbce115dfce9540f9c8520363cb19818b`

# &#x20; - Certificado SHA-256: `2bec02cd1f429827b8683e394499bf2811fbbd49a850dec1ccb84ef9f378c71e`

# 

# \---

# \## ⚖️ Aviso Legal \& Preservação


# Este repositório tem finalidade exclusivamente de \*\*preservação histórica e compatibilidade técnica\*\* para sistemas Android atuais.

# \- \*\*Jogo original (J2ME):\*\* © Gameloft.

# \- \*\*Port Android (LibGDX):\*\* J2Game (`com.gdx.diamondrush` v1.1).

# \- Nenhum asset gráfico, trilha sonora, fase ou mecânica do jogo foi alterado ou comercializado.



