# anderson-tradeimport streamlit as st

# Configuração Visual
st.set_page_config(page_title="Binola Master", layout="centered")

st.title("🎯 Assistente Binola M5")
st.write("Insira os dados do gráfico para análise de confluência.")

# --- ÁREA DE ENTRADA (M5) ---
col1, col2 = st.columns(2)

with col1:
    ema5 = st.number_input("EMA 5 (Vermelha)", format="%.5f", help="Valor da média curta")
    sma20 = st.number_input("SMA 20 (Verde)", format="%.5f", help="Valor da média longa")

with col2:
    macd = st.number_input("MACD Histograma", format="%.5f")
    pavio = st.checkbox("🚩 Tem Pavio Longo?")

# --- LÓGICA DO SEU SISTEMA ---
# Regra: SMA define tendência. EMA cruza para sinalizar. MACD confirma.
if ema5 > sma20 and macd > 0:
    if pavio:
        resultado, cor, desc = "AGUARDAR", "#FFA500", "Rejeição detectada (Pavio). Risco de reversão!"
    else:
        resultado, cor, desc = "🚀 CALL", "#008000", "Tendência de ALTA com força. Confluência total!"

elif ema5 < sma20 and macd < 0:
    if pavio:
        resultado, cor, desc = "AGUARDAR", "#FFA500", "Rejeição detectada (Pavio). Risco de reversão!"
    else:
        resultado, cor, desc = "📉 PUT", "#FF0000", "Tendência de BAIXA com força. Confluência total!"

else:
    resultado, cor, desc = "⌛ NEUTRO", "#808080", "Sem confluência clara. Aguarde o cruzamento das médias."

# --- EXIBIÇÃO DO SINAL ---
st.markdown(f"""
    <div style="background-color:{cor}; padding:30px; border-radius:15px; text-align:center; color:white;">
        <h1 style="margin:0;">{resultado}</h1>
        <p style="font-size:1.2em; opacity:0.9;">{desc}</p>
    </div>
""", unsafe_allow_html=True)

# --- DIÁRIO DE TRADES ---
st.divider()
st.subheader("📝 Registro da Sessão")
if 'w' not in st.session_state: st.session_state.w = 0
if 'l' not in st.session_state: st.session_state.l = 0

c1, c2, c3 = st.columns(3)
if c1.button("✅ WIN"): st.session_state.w += 1
if c2.button("❌ LOSS"): st.session_state.l += 1
if c3.button("Resetar"): st.session_state.w = 0; st.session_state.l = 0

st.metric("Assertividade", f"{st.session_state.w}W - {st.session_state.l}L")
