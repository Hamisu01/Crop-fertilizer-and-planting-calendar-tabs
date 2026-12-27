# Crop-fertilizer-and-planting-calendar-tabs
This Pull Request contains my assigned frontend contributions to the Farmguide-AI project: Crop&amp;fertilizer and Calendar tabs
import gradio as gr

CROPS = ["Maize", "Rice", "Sorghum", "Millet", "Groundnut", "Cowpea"]
STATES = ["Kano"]
SEASONS = ["Rainy", "Dry"]

NO_RECOMMENDATION = (
    "We cannot provide a reliable recommendation with the information supplied. "
    "Please check your inputs or provide additional farming details."
)
NO_CALENDAR = (
    "Planting information for this crop and location is currently unavailable. "
    "Please try another location or consult a local agricultural extension officer."
)
ERROR = "Something went wrong. Please try again."
EMPTY = "Fill in the form, then your result will appear here."

THEME = gr.themes.Soft(
    primary_hue=gr.themes.colors.green,
    secondary_hue=gr.themes.colors.amber,
    neutral_hue=gr.themes.colors.stone,
    radius_size=gr.themes.sizes.radius_lg,
    text_size=gr.themes.sizes.text_lg,
    font=[gr.themes.GoogleFont("Nunito Sans"), "sans-serif"],
)

CSS = """ .gradio-container { max-width: 1040px !important; margin: auto !important; } #banner { background: #14532d; border-bottom: 8px solid #eab308; border-radius: 16px; padding: 28px 24px; } #banner h1 { color: #ffffff; margin: 0; font-size: 2.2rem; font-weight: 800; } #banner p { color: #fef9c3; margin: 6px 0 0; } .result { border: 1px solid var(--border-color-primary); border-left: 6px solid #16a34a; border-radius: 14px; background: var(--block-background-fill); padding: 20px !important; min-height: 260px; } .action { font-weight: 700 !important; } """

HEADER = """ <div id="banner"> <h1>🌾 Farm Guide AI</h1> <p>Information only. Confirm with an agricultural extension officer.</p> </div> """

try:
    from src.backend import service as backend
except ImportError:
    backend = None


def show(function_name, no_info_message, *values):
    if backend is None:
        return "The backend is not connected yet."
    try:
        values = [v or "" for v in values]
        result = getattr(backend, function_name)(*values)
        status = result["status"]
        if status == "error":
            return result.get("answer") or ERROR
        if status == "no_info":
            parts = [no_info_message]
        else:
            parts = [result.get("answer") or ERROR]
        if result.get("warnings"):
            items = "\n".join(f"- {w}" for w in result["warnings"])
            parts.append(f"### ⚠️ Warnings\n{items}")
        if result.get("source"):
            parts.append(f"**Source:** {result['source']}")
        return "\n\n".join(parts)
    except Exception as exc:
        print(f"{function_name} failed: {exc!r}")
        return ERROR


def result_area():
    with gr.Column(min_width=300):
        return gr.Markdown(EMPTY, line_breaks=True, elem_classes="result")


def buttons(button_text):
    with gr.Row():
        clear = gr.Button("Clear", variant="secondary")
        action = gr.Button(button_text, variant="primary", elem_classes="action")
    return clear, action


def connect(function_name, no_info_message, clear, action, inputs, defaults, output):
    action.click(
        fn=lambda *v: show(function_name, no_info_message, *v),
        inputs=inputs,
        outputs=output,
        show_progress="full",
    )
    clear.click(fn=lambda: [*defaults, EMPTY], outputs=[*inputs, output])


def crop_dropdown():
    return gr.Dropdown(CROPS, value=None, label="🌱 Crop (required)")


def state_dropdown():
    return gr.Dropdown(STATES, value="Kano", label="📍 State (required)")


def crop_fertilizer_tab():
    with gr.Tab("🌱 Crop & Fertilizer"):
        with gr.Tabs():
            with gr.Tab("Crop recommendation"):
                with gr.Row(equal_height=False):
                    with gr.Column(min_width=300):
                        state = state_dropdown()
                        soil = gr.Textbox(label="🟤 Soil type (optional)",
                                          placeholder="For example: sandy, loamy, clay")
                        season = gr.Dropdown(SEASONS, value=None,
                                             label="🌦️ Season (optional)")
                        clear, action = buttons("Recommend")
                    output = result_area()
                connect("recommend_crop", NO_RECOMMENDATION, clear, action,
                        [state, soil, season], ["Kano", "", None], output)

            with gr.Tab("Fertilizer recommendation"):
                with gr.Row(equal_height=False):
                    with gr.Column(min_width=300):
                        crop = crop_dropdown()
                        state = state_dropdown()
                        soil = gr.Textbox(label="🟤 Soil information (optional)",
                                          placeholder="For example: sandy soil")
                        stage = gr.Textbox(label="🌿 Farming stage (optional)",
                                           placeholder="For example: at planting")
                        clear, action = buttons("Recommend")
                    output = result_area()
                connect("recommend_fertilizer", NO_RECOMMENDATION, clear, action,
                        [crop, state, soil, stage], [None, "Kano", "", ""], output)


def planting_calendar_tab():
    with gr.Tab("📅 Planting Calendar"):
        with gr.Row(equal_height=False):
            with gr.Column(min_width=300):
                crop = crop_dropdown()
                state = state_dropdown()
                clear, action = buttons("View Calendar")
            output = result_area()
        connect("planting_calendar", NO_CALENDAR, clear, action,
                [crop, state], [None, "Kano"], output)


if __name__ == "__main__":
    style = {"theme": THEME, "css": CSS}
    new_gradio = int(gr.__version__.split(".")[0]) >= 6

    with gr.Blocks(title="Farm Guide AI", **({} if new_gradio else style)) as demo:
        gr.HTML(HEADER)
        with gr.Tabs():
            crop_fertilizer_tab()
            planting_calendar_tab()
    demo.launch(**(style if new_gradio else {}))
