import html
import json
import streamlit as st
import pandas as pd
import streamlit.components.v1 as components

st.set_page_config(page_title="Etiquetas Medicamentos Pacientes", layout="wide")

st.title("🏷️ Impresor Etiquetas Medicamentos Pacientes")

# --- 1. Inicialización del Estado ---
if "df_original" not in st.session_state:
    st.session_state.df_original = None
if "seleccionados" not in st.session_state:
    st.session_state.seleccionados = set()
if "archivo_actual" not in st.session_state:
    st.session_state.archivo_actual = None
if "prev_filtros" not in st.session_state:
    st.session_state.prev_filtros = None

# --- 2. Barra Lateral ---
with st.sidebar:
    st.header("⚙️ Configuración de Etiqueta")
    width = st.number_input("Ancho del rollo (mm)", min_value=10, value=50)
    height = st.number_input("Alto de etiqueta (mm)", min_value=5, value=20)
    gap = st.number_input("Separación / Gap (mm)", min_value=0, value=3)
    st.divider()
    base_font_size = st.slider("Tamaño fuente (Paciente)", 6, 20, 8)

# --- 3. Carga del Archivo Excel ---
uploaded_file = st.file_uploader("📂 Carga tu archivo Excel", type=["xlsx"])

if uploaded_file:
    archivo_id = f"{uploaded_file.name}_{uploaded_file.size}"
    if st.session_state.archivo_actual != archivo_id:
        df = pd.read_excel(uploaded_file)
        df.columns = df.columns.str.lower().str.strip()

        if "paciente" not in df.columns or "articulo" not in df.columns:
            st.error("⚠️ El Excel debe contener las columnas 'paciente' y 'articulo'.")
            st.stop()

        st.session_state.df_original = df
        st.session_state.seleccionados = set(df.index)
        st.session_state.archivo_actual = archivo_id
        st.session_state.prev_filtros = {}

    @st.fragment
    def panel_filtrado_e_impresion(ancho_mm: int, alto_mm: int, gap_mm: int, tam_fuente: int):
        df_trabajo = st.session_state.df_original.copy()

        # --- 4. Filtros Dinámicos (Multiselección por Campo) ---
        st.markdown("### 🔍 Filtros de Búsqueda")
        st.caption("Si dejás un filtro vacío, se incluyen todos los valores de ese campo. Si elegís uno o más valores, se filtran todos ellos.")
        columnas_filtro = [col for col in df_trabajo.columns if col not in ["paciente", "articulo"]]

        filtros_activos = {}
        if columnas_filtro:
            cols_ui = st.columns(min(len(columnas_filtro), 4))
            for idx, col in enumerate(columnas_filtro):
                with cols_ui[idx % 4]:
                    opciones = sorted(
                        df_trabajo[col].dropna().unique().astype(str).tolist()
                    )
                    seleccion = st.multiselect(
                        f"Filtrar por {col.capitalize()}",
                        options=opciones,
                        default=[],
                        placeholder="Todos",
                        key=f"filter_{col}",
                    )
                    if seleccion:
                        filtros_activos[col] = tuple(seleccion)

        # Aplicar Filtros (coincidencia con cualquiera de los valores elegidos en cada columna)
        df_filtrado = df_trabajo.copy()
        for col, vals in filtros_activos.items():
            df_filtrado = df_filtrado[df_filtrado[col].astype(str).isin(vals)]

        indices_visibles = set(df_filtrado.index)

        # Opción B: al cambiar filtros, se desmarcan los que no cumplen y
        # al dejar un filtro vacío ("Todos"), se vuelven a marcar los registros visibles que cumplen.
        if st.session_state.prev_filtros != filtros_activos:
            st.session_state.seleccionados = set(indices_visibles)
            st.session_state.prev_filtros = dict(filtros_activos)
        else:
            st.session_state.seleccionados.intersection_update(indices_visibles)

        # --- 4.5 Criterio de Ordenamiento Explícito en Python ---
        st.markdown("### ↕️ Orden de Impresión")
        col_sort1, col_sort2, _ = st.columns([2, 1.5, 3.5])

        df_original_cols = list(df_trabajo.columns)
        with col_sort1:
            columna_orden = st.selectbox(
                "Ordenar registros por:",
                df_original_cols,
                index=df_original_cols.index("paciente") if "paciente" in df_original_cols else 0,
                key="sort_col",
            )
        with col_sort2:
            sentido_orden = st.radio(
                "Sentido:", ["Ascendente (A-Z)", "Descendente (Z-A)"], horizontal=True, key="sort_dir"
            )

        ascendente = sentido_orden == "Ascendente (A-Z)"
        df_filtrado = df_filtrado.sort_values(by=columna_orden, ascending=ascendente)

        st.divider()

        # --- 5. Controles de Selección ---
        st.markdown("### 🎛️ Controles de Selección")

        col_g1, col_g2, _ = st.columns([1.5, 1.5, 4])
        with col_g1:
            if st.button("📋 SELECCIONAR TODO EL EXCEL", use_container_width=True, key="btn_sel_all"):
                st.session_state.seleccionados = set(st.session_state.df_original.index)
                st.rerun(scope="fragment")
        with col_g2:
            if st.button("🗑️ DESLECCIONAR TODO EL EXCEL", use_container_width=True, key="btn_desel_all"):
                st.session_state.seleccionados = set()
                st.rerun(scope="fragment")

        if filtros_activos:
            col_f1, col_f2, _ = st.columns([1.5, 1.5, 4])
            with col_f1:
                if st.button("✅ Seleccionar solo Filtrados", use_container_width=True, key="btn_sel_filt"):
                    st.session_state.seleccionados.update(indices_visibles)
                    st.rerun(scope="fragment")
            with col_f2:
                if st.button("❌ Desmarcar solo Filtrados", use_container_width=True, key="btn_desel_filt"):
                    st.session_state.seleccionados.difference_update(indices_visibles)
                    st.rerun(scope="fragment")

        st.divider()

        # --- 6. Tabla Maestra Segura ---
        total_seleccionados = len(st.session_state.seleccionados)
        st.markdown(
            f"#### 📊 Registros en pantalla: {len(df_filtrado)} | "
            f"Total General a Imprimir: **{total_seleccionados}** etiquetas."
        )

        df_filtrado["imprimir"] = df_filtrado.index.isin(st.session_state.seleccionados)
        cols = ["imprimir"] + [c for c in df_filtrado.columns if c != "imprimir"]
        df_filtrado = df_filtrado[cols]

        edited_df = st.data_editor(
            df_filtrado,
            hide_index=False,
            column_config={"imprimir": st.column_config.CheckboxColumn("¿Imprimir?", default=False)},
            disabled=[col for col in df_filtrado.columns if col != "imprimir"],
            use_container_width=True,
            key="tabla_maestra_segura",
        )

        # Sincronizar cambios hechos en la tabla visible
        for indice_real, row in edited_df.iterrows():
            if row["imprimir"]:
                st.session_state.seleccionados.add(indice_real)
            else:
                st.session_state.seleccionados.discard(indice_real)

        # --- 7. Impresión Directa vía HTML + CSS @page + window.print() ---
        st.markdown("---")
        if len(st.session_state.seleccionados) > 0:
            ids_ordenados_visibles = [
                idx for idx, r in edited_df.iterrows() if r["imprimir"]
            ]
            df_impresion = st.session_state.df_original.loc[ids_ordenados_visibles]

            alto_total_mm = alto_mm + gap_mm
            font_articulo = round(tam_fuente * 0.8, 2)

            bloques_etiquetas = []
            for _, row in df_impresion.iterrows():
                paciente_seguro = html.escape(str(row["paciente"]).upper())
                articulo_seguro = html.escape(str(row["articulo"]))
                bloques_etiquetas.append(
                    f"""
                    <div class="etiqueta">
                        <div class="paciente">{paciente_seguro}</div>
                        <div class="articulo">{articulo_seguro}</div>
                    </div>
                    """
                )

            html_imprimible = f"""<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Etiquetas para Imprimir</title>
<style>
  @page {{
    size: {ancho_mm}mm {alto_total_mm}mm;
    margin: 0;
  }}
  * {{
    box-sizing: border-box;
  }}
  body {{
    margin: 0;
    padding: 0;
    font-family: Helvetica, Arial, sans-serif;
    background: #f5f5f5;
  }}
  .etiqueta {{
    width: {ancho_mm}mm;
    height: {alto_total_mm}mm;
    padding: 4mm 1.5mm 0 1.5mm;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    text-align: center;
    page-break-after: always;
    break-after: page;
    background: #ffffff;
    overflow: hidden;
  }}
  .etiqueta:last-child {{
    page-break-after: auto;
    break-after: auto;
  }}
  .paciente {{
    font-size: {tam_fuente}pt;
    font-weight: 700;
    line-height: 1.25;
    width: 100%;
    word-wrap: break-word;
  }}
  .articulo {{
    font-size: {font_articulo}pt;
    font-weight: 400;
    line-height: 1.2;
    margin-top: 0.8mm;
    width: 100%;
    word-wrap: break-word;
  }}
  @media print {{
    body {{
      background: #ffffff;
    }}
  }}
</style>
</head>
<body>
{"".join(bloques_etiquetas)}
<script>
  window.addEventListener("load", function () {{
    setTimeout(function () {{
      window.focus();
      window.print();
    }}, 250);
  }});
  window.addEventListener("afterprint", function () {{
    setTimeout(function () {{
      window.close();
    }}, 150);
  }});
</script>
</body>
</html>"""

            html_json = json.dumps(html_imprimible).replace("</script>", "<\/script>")

            componente_boton = f"""
            <div style="display: flex; justify-content: center; margin: 10px 0;">
                <button
                    id="btn-imprimir-directo"
                    style="
                        background-color: #ff4b4b;
                        color: white;
                        border: none;
                        border-radius: 8px;
                        padding: 12px 24px;
                        font-size: 16px;
                        font-weight: 600;
                        cursor: pointer;
                        width: 100%;
                    "
                >
                    🖨️ Abrir ventana de impresión (Ctrl + P) — {len(df_impresion)} etiquetas
                </button>
            </div>
            <script>
                (function() {{
                    const btn = document.getElementById("btn-imprimir-directo");
                    const contenidoHtml = {html_json};
                    btn.addEventListener("click", function() {{
                        const blob = new Blob([contenidoHtml], {{ type: "text/html;charset=utf-8" }});
                        const url = URL.createObjectURL(blob);
                        const win = window.open(url, "_blank");
                        if (!win) {{
                            alert("El navegador bloqueó la ventana emergente. Permití popups para este sitio.");
                            URL.revokeObjectURL(url);
                            return;
                        }}
                        setTimeout(() => URL.revokeObjectURL(url), 60000);
                    }});
                }})();
            </script>
            """
            components.html(componente_boton, height=75)
        else:
            st.info("💡 Selecciona registros o utiliza los botones de control para habilitar la impresión.")

    panel_filtrado_e_impresion(width, height, gap, base_font_size)

else:
    st.session_state.df_original = None
    st.session_state.seleccionados = set()
    st.session_state.archivo_actual = None
    st.session_state.prev_filtros = None
