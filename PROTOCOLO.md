# Protocolo do X-Watch Prisma (IDO IDW26), extraído do VeryFit 3.7.1

Fonte: `com.watch.life` 3.7.1 (APKPure), biblioteca nativa `lib/armeabi-v7a/libVeryFitMulti.so`
(pacote Java `com.veryfit.multi.nativeprotocol`). O app Java só passa um JSON e um número de evento
(`Protocol.WriteJsonData(json, evt)`); quem monta os bytes é essa biblioteca em C.

## Formato geral (protocolo "legado" de 20 bytes)

`[cmd][key][dados…]`, no máximo 20 bytes por pacote (`PROTOCOL_TX_MAX_SIZE`), escrito em `0x0AF6`;
as respostas chegam em `0x0AF7` começando pelos mesmos `cmd key`.

| cmd | Grupo |
|---|---|
| `01` | OTA / atualização (não usar) |
| `02` | Consultas (GET) |
| `03` | Configurações (SET) |
| `04` | Vínculo (bind/auth) — `04 02` desvincula, cuidado |
| `05` | Notificações e chamadas |
| `06` | Controle (música, câmera, medir pressão…) |
| `07` | Eventos vindos do relógio |
| `08` | Sincronização de saúde (histórico v2) |
| `0A` | Clima |
| `F0` | Sistema (reboot/shutdown — **não usar**) |
| `33 DA AD …` | Protocolo v3 (quadros com CRC16) |

## Comandos confirmados no código

### Dados de hoje — `02 A0` (GET_LIVE_DATA)
Envio: `02 A0`. Resposta (offsets a partir do `02`):

| bytes | campo |
|---|---|
| 2–5 | passos (uint32 LE) |
| 6–9 | calorias kcal (uint32 LE) |
| 10–13 | distância em metros (uint32 LE) |
| 14–17 | tempo ativo em segundos (uint32 LE) |
| 18 | batimento atual (bpm) |

### Acertar hora — `03 01` (SET_TIME)
`03 01 [ano LE16] [mês] [dia] [hora] [min] [seg] [dia da semana]`
(o dia da semana segue a convenção da IDO; a página usa segunda = 0, ainda **não confirmado** no relógio).

### Histórico de saúde v2 — `08 xx` (src/main/cpp/protocol/v2_health_sync/protocol_health.c)
- Início: `08 01 01 00`. O relógio responde `08 01 …` com os dias guardados por tipo
  (log do app: "sport day, sleep day, heart rate, bp_day").
- Para cada tipo: `08 <key> 01` pede, o relógio manda vários pacotes numerados, e o app fecha com `08 <key> 02`.
  Keys usadas, na ordem do app: `03, 05, 04, 06, 07, 08, 09, 0A`.
- Fim/parar: `08 02 00`.
- O formato de cada pacote de dados ainda precisa ser capturado no relógio real (botão "Iniciar histórico").
- Relógios mais novos podem usar o histórico **v3** (eventos `START_SYNC_V3_HEALTH`, protocolo `33 DA AD`).
  A resposta de `02 02` (tabela de funções) diz qual o seu relógio suporta.

## Histórico de saúde v3 (protocol_v3_health_client.c)

Testado no X-Watch Prisma: ele **não responde** ao v2 (`08 01 01 00`), então deve usar o v3.

**Quadro v3** (mensagem cortada em pacotes BLE, cada um começando com `0x33`):
`[DA AD DA AD][versão 01][tamanho LE16][cmd_id LE16][seq LE16][dados…][CRC16 LE]`
(tamanho = 11 + dados, sem o CRC; o CRC cobre a mensagem a partir de `DA`).

**Pedido de histórico:** `cmd_id = 0x0004`, dados de 5 bytes:
`[operação: 00 start / 01 stop][tipo][flag][offset LE16]`.
As respostas com os dados devem vir com `cmd_id = 0x0005` (log do app: "repeated get health data(cmd_id=0x5)").

| Tipo | Dado |
|---|---|
| `01` | SpO2 |
| `02` | Estresse (pressure) |
| `03` | Batimentos |
| `04` | Atividade / passos |
| `05` | GPS |
| `06` | Natação |
| `07` | Sono |
| `08` | Exercícios |
| `09` | Ruído |
| `0A` | Temperatura |
| `0B` | Exercício por minuto |
| `0C` | Pressão arterial |
| `0E` | Respiração |
| `10` | HRV |
| `13` | ECG |
| `18` | SpO2 contínuo |
| `19` | HRV contínuo |

### Resposta (confirmada no relógio real)
O relógio responde no **mesmo cmd `0x0004`** (não em `0x0005`) e manda exatamente "tamanho" bytes; o CRC
pode não vir. Corpo da resposta:

| bytes | campo |
|---|---|
| 0 | operação |
| 1 | tipo |
| 3–4 | posição inicial |
| 7–8 | tamanho do cabeçalho do tipo |
| 9–12 | tamanho dos dados (0 = nada guardado) |
| 13 | ? |
| 14… | cabeçalho do tipo, depois os dados |

**Sono (tipo 07)**, cabeçalho de 40 bytes (offsets a partir do byte 14):

| bytes | campo |
|---|---|
| 2–7 | início: ano LE16, mês, dia, hora, minuto |
| 8–13 | fim: mesmo formato |
| 14–15 | total em minutos |
| 16–17 / 18–19 / 20–21 / 22–23 | minutos acordado / leve / profundo / REM |
| 28 | quantidade de pares de fase |

Dados do sono: pares `[fase][minutos]`, fase 1 = acordado, 2 = leve, 3 = REM, 4 = profundo.
Conferido: a soma dos pares bate com os totais do cabeçalho.

**Batimentos (tipo 03)**: cabeçalho de 31 bytes (começa com a data, ano LE16/mês/dia); formato dos dados ainda não decifrado.

## Mostradores (v3) — testado no relógio real

| cmd_id | Função | Dados |
|---|---|---|
| `0x0006` | Listar mostradores instalados | nenhum |
| `0x0007` | Info da tela | nenhum |
| `0x0008` | Consultar / usar mostrador | `[operação][nome, 30 bytes com zeros]` |
| `0x0032` | Configurar mostrador de foto (cores, posição) | ainda não decifrado |

Operações do `0x0008` (`WatchPlateOperation`): **0 = consultar o ativo, 1 = usar, 2 = APAGAR**, 3 = preparar instalação
(`[03][nome 30][tamanho uint32]`, usado antes de transferir um mostrador novo).
Resposta: `[código de erro][operação][nome 30]`.

No X-Watch Prisma: mostradores `7856cw1.iwf` … `7856cw8.iwf` (fábrica) e `custom1.iwf` (foto do VeryFit).
Tela: 240 × 286 px, 16 bits de cor (`0x0007` → bytes 10–11 largura, 12–13 altura, 18 bits), plataforma "139".

## Transferência de arquivo (data_tran.c) — decifrada

Validada executando o próprio `data_tran.c` do VeryFit num emulador ARM com um relógio simulado (ainda não testada no relógio real). Todos os pacotes vão no **0x0AF6 sem resposta**; as respostas `D1` chegam no **0x0AF7**. `P` = tamanho do pacote (MTU do app; com P ≥ 8 + nome, o nome vai inteiro; senão vão só 12 bytes).

| Passo | App → relógio | Relógio → app |
|---|---|---|
| (opcional, se a tabela de funções pedir) | `D1 08 FF [tamanho original u32 LE] 02 [nome]` | `D1 08 00` |
| início | `D1 01 [tipo FF] [tamanho u32 LE] [compressão 02] [nome]` | `D1 01 00` ok; `18`/`19` = organizando memória, `[3]` = segundos para esperar |
| PRN | `D1 05 [PRN]` (10) | `D1 05 00` |
| dados | `D1 02 00 [até P−3 bytes]`, PRN pacotes seguidos | depois de cada PRN (e no fim): `D1 02 [erro] [soma u32 LE] [offset u32 LE]` |
| fim | `D1 03 [soma total u32 LE]` | `D1 03 00` = aceito |

- **Soma** = soma simples (u32) de todos os bytes enviados até ali. O app confere soma e offset em cada aviso.
- **Mostrador:** nome `custom1.iwf.lz`, tipo 255, compressão 2, arquivo = `.iwf` comprimido em blocos de `blockSize` (4096): cada bloco `[tamanho comprimido u32 big-endian][FastLZ nível 2]`. O compressor da página gera exatamente o mesmo arquivo que `mkWatchFace::makeCompressionFile`.
- Depois do envio o VeryFit ativa o mostrador (`0x0008` operação 1).
- Bits da tabela de funções usados: `+0x7f` bit 0 manda o `D1 08`; `+0x02` bit 0 permite continuar envio interrompido; `+0xc9` bit 0 espera `D1 02` no fim.

## Observações do relógio real
- `02 A0`: passos, calorias e distância conferem. O byte 18 veio `A0` em todas as leituras; não parece ser o batimento.
- `03 01` funcionou; o dia da semana com segunda = 0 está certo. Ao corrigir uma data errada o relógio zera o contador do dia.

## Tabela evento → bytes (extraída automaticamente)

Coluna 1 = número do evento que o Java usa; coluna 2 = `cmd key`; coluna 3 = nome no código
(vazio quando o nome não foi resolvido). Comandos `SET` têm dados depois do `cmd key`, com formato próprio.

| Evento | Bytes | Nome |
|---|---|---|
| 100 (0x64) | `03 02` | APP_SET_ALARM |
| 101 (0x65) | `03 20` | APP_SET_LONG_SIT |
| 102 (0x66) | `03 21` | APP_SET_LOST_FIND |
| 104 (0x68) | `03 01` | APP_SET_TIME |
| 105 (0x69) | `03 03` | APP_SET_SPORT_GOAL |
| 106 (0x6a) | `03 04` | APP_SET_SLEEP_GOAL |
| 107 (0x6b) | `03 10` | APP_SET_USER_INFO |
| 108 (0x6c) | `03 11` | APP_SET_UINT |
| 109 (0x6d) | `03 22` | APP_SET_HAND |
| 110 (0x6e) | `03 23` | APP_SET_APP_OS |
| 111 (0x6f) | `03 30` | APP_SET_NOTICE |
| 112 (0x70) | `03 24` | APP_SET_HEART_RATE_INTERVAL |
| 113 (0x71) | `03 25` | APP_SET_HEART_RATE_MODE |
| 114 (0x72) | `03 28` | APP_SET_UP_HAND_GESTURE |
| 116 (0x74) | `03 29` | APP_SET_DO_NOT_DISTURB |
| 117 (0x75) | `03 2A` | APP_SET_MUISC_ONOFF |
| 118 (0x76) | `03 2B` | APP_SET_DISPLAY_MODE |
| 119 (0x77) | `03 2C` | APP_SET_ONEKEY_SOS |
| 120 (0x78) | `03 50` | APP_SET_HR_SENSOR_PARAM |
| 121 (0x79) | `03 51` | APP_SET_GSENSOR_PARAM |
| 122 (0x7a) | `03 52` | APP_SET_REAL_TIME_SENSOR_DATA |
| 123 (0x7b) | `03 53` | APP_SET_START_MOTOT |
| 124 (0x7c) | `03 12` | APP_SET_WATCH_DIAL |
| 125 (0x7d) | `03 13` | APP_SET_SHORTCUT |
| 126 (0x7e) | `03 14` | APP_SET_BP_CAL |
| 127 (0x7f) | `06 06` | APP_SET_BP_MEASURE |
| 128 (0x80) | `03 EC` | APP_SET_STRESS_CAL |
| 129 (0x81) | `06 07` |  |
| 150 (0x96) | `03 2D` | APP_SET_WEATHER_SWITCH |
| 151 (0x97) | `03 2E` | APP_SET_SPORT_MODE_SELECT |
| 152 (0x98) | `03 31` | APP_SET_SLEEP_PERIOD |
| 153 (0x99) | `0A 01` | APP_WEATCHER_DATA |
| 154 (0x9a) | `03 32` | APP_SET_SCREEN_BRIGHTNESS |
| 155 (0x9b) | `03 33` | APP_SET_CONFIG_GPS |
| 156 (0x9c) | `03 34` | APP_SET_CONTROL_GPS |
| 157 (0x9d) | `03 35` | APP_SET_CONN_PARAM |
| 158 (0x9e) | `03 36` | APP_SET_HOT_START_PARAM |
| 159 (0x9f) | `03 41` | APP_SET_MENSTRUATION |
| 160 (0xa0) | `03 42` | APP_SET_MENSTRUATION_REMIND |
| 161 (0xa1) | `03 43` | APP_SET_CALORIE_DISTANCE_GOAL |
| 162 (0xa2) | `03 44` | APP_SET_SPO2 |
| 163 (0xa3) | `03 45` | APP_SET_PRESSURE |
| 164 (0xa4) | `03 46` | APP_SET_SPORT_MODE_SORT |
| 165 (0xa5) | `03 47` | APP_SET_WALK_REMINDER |
| 166 (0xa6) | `03 48` | APP_SET_BREATHE_TRAIN |
| 167 (0xa7) | `03 49` | APP_SET_ACTIVITY_SWITCH |
| 168 (0xa8) | `03 60` | APP_SET_DRINK_WATER_REMINDER |
| 169 (0xa9) | `0B 01` | APP_SET_IOT_BUTTON_NAME |
| 170 (0xaa) | `0B 02` | APP_BLE_TO_APP_IOT_COMMAND |
| 171 (0xab) | `03 61` | APP_SET_MENU_LIST |
| 172 (0xac) | `03 2F` |  |
| 173 (0xad) | `03 E2` |  |
| 174 (0xae) | `03 E3` |  |
| 175 (0xaf) | `03 55` |  |
| 176 (0xb0) | `03 B4` |  |
| 177 (0xb1) | `03 56` |  |
| 178 (0xb2) | `03 57` |  |
| 179 (0xb3) | `03 E4` |  |
| 181 (0xb5) | `03 62` |  |
| 182 (0xb6) | `03 63` |  |
| 183 (0xb7) | `03 E5` |  |
| 184 (0xb8) | `03 E6` |  |
| 185 (0xb9) | `03 E7` |  |
| 186 (0xba) | `03 E8` |  |
| 187 (0xbb) | `03 E9` |  |
| 188 (0xbc) | `03 EA` |  |
| 190 (0xbe) | `03 EB` |  |
| 191 (0xbf) | `03 ED` |  |
| 192 (0xc0) | `03 EF` |  |
| 193 (0xc1) | `03 F0` |  |
| 194 (0xc2) | `05 06` | APP_SET_NOTICE_CALL_QUICK_REPLY_ON_OFF |
| 195 (0xc3) | `03 F1` | APP_SET_DRINK_WATER_PLAN |
| 196 (0xc4) | `03 F2` | APP_SET_ECG_REMINDER |
| 197 (0xc5) | `03 F3` | APP_SET_GAME_TIME_REMINDER |
| 198 (0xc6) | `03 F5` | APP_SET_STRIDE_DEVICE_SYNC |
| 199 (0xc7) | `03 15` | APP_SET_DURING_EXERCISE |
| 200 (0xc8) | `04 01` | APP_BIND_START |
| 201 (0xc9) | `04 02` | APP_BIND_REMOVE |
| 202 (0xca) | `04 03` | APP_AUTH |
| 204 (0xcc) | `04 05` | APP_SET_ENCRYPTED_AUTH |
| 205 (0xcd) | `04 06` |  |
| 206 (0xce) | `05 07` | APP_SET_LOCATION_INFO_NOTIFY |
| 210 (0xd2) | `03 58` | APP_SET_FALL_MONITORING_SWITCH |
| 211 (0xd3) | `03 59` | APP_SET_SWITCH_MODE |
| 300 (0x12c) | `02 04` | APP_APP_GET_MAC |
| 301 (0x12d) | `02 01` |  |
| 302 (0x12e) | `02 02` | APP_GET_FUNC_TABLE |
| 304 (0x130) | `02 A0` | APP_GET_LIVE_DATA |
| 305 (0x131) | `02 03` |  |
| 306 (0x132) | `02 10` | APP_GET_NOTICE_STATUS |
| 307 (0x133) | `02 20` |  |
| 308 (0x134) | `02 21` |  |
| 309 (0x135) | `09 07` |  |
| 310 (0x136) | `02 A2` | APP_GET_HID_INFO |
| 311 (0x137) | `02 07` |  |
| 312 (0x138) | `02 A3` | APP_GET_GPS_INFO |
| 313 (0x139) | `02 A4` |  |
| 314 (0x13a) | `02 A5` | APP_GET_GPS_STATUS |
| 315 (0x13b) | `02 11` |  |
| 316 (0x13c) | `02 30` | APP_GET_DO_NOT_DISTURB |
| 317 (0x13d) | `02 F0` |  |
| 318 (0x13e) | `02 A6` |  |
| 319 (0x13f) | `02 31` |  |
| 320 (0x140) | `02 40` | APP_GET_ERROR_RECORD |
| 321 (0x141) | `02 05` |  |
| 322 (0x142) | `02 A7` | APP_GET_FLASH_BIN_INFO |
| 323 (0x143) | `02 A8` |  |
| 324 (0x144) | `02 60` |  |
| 325 (0x145) | `02 B0` |  |
| 326 (0x146) | `02 B1` |  |
| 327 (0x147) | `02 B2` |  |
| 328 (0x148) | `02 B3` |  |
| 329 (0x149) | `02 B4` |  |
| 330 (0x14a) | `02 B5` |  |
| 331 (0x14b) | `02 43` |  |
| 332 (0x14c) | `02 47` |  |
| 333 (0x14d) | `02 B6` |  |
| 334 (0x14e) | `02 E9` |  |
| 335 (0x14f) | `02 EA` |  |
| 336 (0x150) | `02 EB` |  |
| 337 (0x151) | `02 F1` |  |
| 338 (0x152) | `02 F2` |  |
| 340 (0x154) | `02 A9` |  |
| 342 (0x156) | `02 22` | APP_GET_UNIT |
| 343 (0x157) | `02 46` |  |
| 344 (0x158) | `02 23` | APP_GET_LEFT_RIGHT_WEAR_SETTINGS |
| 345 (0x159) | `02 15` |  |
| 348 (0x15c) | `02 48` | APP_GET_FIRMWARE_STATUS_INFO |
| 349 (0x15d) | `02 58` |  |
| 351 (0x15f) | `02 32` |  |
| 352 (0x160) | `02 33` | APP_GET_SET_BT_NOTICE |
| 353 (0x161) | `02 34` |  |
| 354 (0x162) | `02 35` |  |
| 356 (0x164) | `02 59` | APP_GET_DEVICE_CMEI |
| 357 (0x165) | `02 5A` |  |
| 359 (0x167) | `02 26` |  |
| 361 (0x169) | `02 49` |  |
| 362 (0x16a) | `02 4B` | APP_GET_FIRMWARE_DISPLAY_VERSION |
| 400 (0x190) | `01 01` | APP_OTA_START |
| 401 (0x191) | `01 02` |  |
| 403 (0x193) | `F0 01` |  |
| 404 (0x194) | `F0 02` |  |
| 405 (0x195) | `03 D1` |  |
| 406 (0x196) | `F0 03` | APP_SHUTDOWN |
| 407 (0x197) | `01 03` |  |
| 408 (0x198) | `F0 04` |  |
| 409 (0x199) | `F0 05` |  |
| 421 (0x1a5) | `02 F3` |  |
| 422 (0x1a6) | `02 08` |  |
| 423 (0x1a7) | `02 63` |  |
| 424 (0x1a8) | `02 45` |  |
| 425 (0x1a9) | `02 44` |  |
| 511 (0x1ff) | `06 32` |  |
| 512 (0x200) | `06 50` |  |
| 513 (0x201) | `06 33` |  |
| 516 (0x204) | `06 67` |  |
| 517 (0x205) | `06 70` |  |
| 518 (0x206) | `06 62` |  |
| 577 (0x241) | `07 40` |  |
| 578 (0x242) | `07 A0` |  |
| 579 (0x243) | `07 A1` |  |
| 580 (0x244) | `07 60` |  |
| 582 (0x246) | `07 70` |  |
| 583 (0x247) | `07 71` |  |
| 591 (0x24f) | `07 61` |  |
| 900 (0x384) | `FF 01` | APP_PROTOCOL_TEST_CMD_1 |
| 1000 (0x3e8) | `B1 01` | IBEACON_WRITE_HEAD |
| 1002 (0x3ea) | `B1 02` |  |
| 1004 (0x3ec) | `B1 03` | IBEACON_WRITE_PASSWORD |
| 1006 (0x3ee) | `B1 04` |  |
| 1008 (0x3f0) | `B1 05` | IBEACON_GET_UUID |
| 5510 (0x1586) | `03 E1` |  |
| 6500 (0x1964) | `0A 02` |  |
| 6501 (0x1965) | `0A 03` |  |
| 6502 (0x1966) | `0A 04` |  |
| 6503 (0x1967) | `0A 05` |  |
| 6504 (0x1968) | `0A 06` |  |
| 7625 (0x1dc9) | `11 30` |  |
| 7901 (0x1edd) | `AA FE` |  |

## Como foi extraído (para refazer numa versão nova)
1. `unzip` do `.xapk` → `com.watch.life.apk` + `config.armeabi_v7a.apk` (tem as `.so`).
2. `llvm-objdump -d --triple=thumbv7a-linux-androideabi libVeryFitMulti.so` (o código está sem otimização).
3. Nomes dos eventos: função `protocol_util_vbus_evt_to_str` (cadeia de `cmp`).
4. Bytes: switch grande na região 0x18667c–0x188a20, onde cada caso grava `cmd` em `[sp+0x110]` e `key` em `[sp+0x111]`
   antes de `protocol_write_set_head`.
5. Layout das respostas: funções do `jni_json_set_init` que convertem a struct em JSON (`totalStep`, `heartRate`…).

## Arquivo de mostrador `.iwf` (confirmado)

Gerado por `mkWatchFace::makeIwfFile` (`make_iwf_file(pasta, saída, formato, compressão, tile_w, tile_h)`) em `libVeryFitMulti.so`. O VeryFit chama com os dados da resposta "info da tela" (`0x0007`).

**Resposta `0x0007` (versão sem byte de versão):** `[família 10 bytes "139"][largura LE16 @10][altura LE16 @12][formato u8 @14][sizex100 LE16 @15][blockSize LE16 @17]`. No X-Watch Prisma: 240 × 286, formato **0x85 (133)**, sizex100 0, bloco 4096.

**Molde do mostrador de foto:** baixado pelo VeryFit de `life-content.idoocloud.com/otaFace/<uuid>.zip` (pasta `custom1/` com `app.json`, `iwf.json`, imagens e um `custom1.zip` interno com os recursos). O `.iwf` é montado a partir do `custom1.zip` interno.

**Formato:**
- Cabeçalho: `69 77 66 00` ("iwf\0"), versão LE16 = 1, quantidade N LE16.
- N entradas de 40 bytes: nome (32 bytes, zeros no fim), offset LE32 (absoluto no arquivo), tamanho LE32.
- Dados na mesma ordem. Os JSON (`iwf.json`, `font.json`) entram como texto.
- Imagens viram blocos `RAW`: `52 41 57 00`, largura LE16, altura LE16, formato u8, 7 bytes zero, pixels.
  - Formato 0x85: RGB565 **big-endian**, linhas de cima para baixo (o BMP é de baixo para cima). Convertido do BMP de 16 bits (RGB555, verde estendido `g6 = g5<<1 | g5>>4`) ou de 24 bits (`R>>3, G>>2, B>>3`).
  - Fontes de 4 bits saem como formato 0x66; o PNG com alfa (`red_point`) sai como 0x85 0x66 com tamanho.
- O `custom1` tem 36 recursos e 228.119 bytes. Para trocar a foto basta substituir `bg.bmp` (240 × 286) e `preview.bmp` (174 × 196) e recalcular os offsets.

**Validação:** o `.iwf` de referência (`mostrador/custom1-base.iwf`) foi gerado executando o próprio código ARM do VeryFit num emulador (Unicorn) com o molde original, formato 0x85, compressão 0, tabela de funções zerada. O montador em JavaScript da página reproduz esse arquivo byte a byte (exceto a prévia, que é recortada da foto).

**Envio:** ver "Transferência de arquivo". O `.iwf` vai comprimido (`.iwf.lz`).

### Resposta da lista de mostradores (v3 0x0006)

`[versão u8][quantidade u16 LE][espaços livres u16 LE][tamanho máximo u16 LE, KB]` e depois `quantidade` itens `[tipo u8][tamanho do nome u8][3 bytes][nome]`, ex. `01 0B 00 00 00 "7856cw1.iwf"`. No XS-1 (dez. 2026): 9 mostradores, 1 livre, máximo 1024. Campos do JSON do VeryFit: version, availableCount, fileMaxSize, item[].fileName (`jni_watch_face_init`, 0x14a1e8).

Vários mostradores de foto: a página troca `"name"`/`"description"` do `iwf.json` e envia `customN.iwf.lz`. Confirmado no relógio: `custom2.iwf.lz` foi aceito e ativado. A resposta 0x0008 com erro 5 = nome não encontrado.

Apagar: `0x0008` operação 2 com o nome. Resposta `[erro][operação][nome]` (0 = OK, 5 = não encontrado). A página só deixa apagar depois de saber qual está ativo e nunca apaga o ativo.

### Estilo da hora (mostrador de foto)

Igual ao VeryFit (`ActionsPhotoDial.replaceTempCwdConfig`): troca `x`/`y` dos itens `time`, `day` e `week` do `iwf.json` pelas posições do `app.json` do molde (tipos 1, 3, 7, 9 = cantos) e põe `fgcolor` = `0xFF` + RRGGBB. Paleta do VeryFit: BFA8FF FF3333 826F60 FF8542 5CA4AC 7DC498 4694FF 4C68BE 718B83 B4C21D CC8A89 FFD508 FDF19F FFE0BF C4DAE9 F2F2F2.
Números e dias da semana são imagens `RAW` formato `0x66`: 4 bits de opacidade por pixel, 2 pixels por byte (nibble alto = pixel da esquerda), linhas de (w+1)/2 bytes; o relógio pinta com o `fgcolor`. A página pode redesenhar `num_0..10` (28×44 e 20×44 para os dois-pontos), `num_date_0..9` (16×26) e `week_en_*` (62×26) com outra fonte, mantendo os tamanhos.

## Tempo, ajustes e mensagens (decifrados rodando a libVeryFitMulti.so no emulador)

O VeryFit manda cada comando como JSON para `WriteJsonData(json, evt)`; a biblioteca converte para bytes. Rodando `jni_json_data_notice_data_handle` no emulador (depois de `protocol_init` e dos `jni_*_init`) dá para ver os bytes exatos. Números de evento em `mandrake/basilisk.java`.

| Ajuste | evt | Bytes |
|---|---|---|
| Hora | 104 | `03 01 [ano u16][mês][dia][h][min][s][dia da semana seg=0][00×4][fuso u16]` (fuso em horas; negativo vira 12+|fuso|) |
| Meta | 105 | `03 03 00 [passos u32] 00 00 [caminhada u16] [tipo=1] [aviso AA/55] [hora u32]` |
| Lembrete para se mexer | 101 | `03 20 [ini h][ini m][fim h][fim m][intervalo u16][bit0 ligado, bits1..7 seg..dom] 00` |
| Batimentos | 113 | `03 25 [modo 88 auto/99 contínuo/55 desl.][tem horário][ini h m][fim h m][intervalo]` |
| Levantar o pulso | 114 | `03 28 [AA/55][segundos acesa][tem horário][ini h m][fim h m]` |
| Não perturbe | 116 | `03 29 [AA/55][ini h m][fim h m][tem horário 2=sim] 00 [sesta AA/55][ini h m][fim h m][dia todo][inteligente]` |
| Liga o tempo | 150 | `03 2D AA` |
| SpO2 | 162 | `03 44 [AA/55][ini h m][fim h m][aviso baixo AA/55][valor][notificar][intervalo]` |

Tempo v3 (evt 5045, cmd `0x003A`, versão 1, 201 bytes): `[1][mês][dia][h][min][s][dia da semana dom=0][tipo][temp][máx][mín]` (temperaturas +100), 24 horas × `[tipo][temp][chuva %]`, `[ar u16][chuva u16][umidade][UV][vento Beaufort][nascer h m][pôr h m]`, 7 dias × `[tipo][máx][mín]`, `[vento km/h][pressão u32 hPa×100]`, 5 zeros, `[tamanho][cidade UTF-8, até 75]`.

Mensagem v3 (evt 5012, cmd `0x000B`): `01 00 [tem contato][tem telefone][tem texto][tipo] 30 [msgID u32] 00×6` e, para cada campo presente, `01 [tamanho u32] [UTF-8]`. Limites do app: contato e telefone 32 bytes, texto 64/128/250.
