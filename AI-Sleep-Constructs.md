_A framework for chronological intelligence in stateful AI systems._

**AI Sleep Constructs** introduces engineered sleep cycles for artificial intelligence models — enabling offline optimization, self-healing, and adaptive learning through biologically inspired light and deep sleep modes. This repository includes both the technical note and the reference Python implementation.

**Core Features**

* Light & deep sleep cycles for model maintenance and self-repair
* Gradient clipping, KV-cache fusion, and semantic consolidation
* Cross-model Cache-to-Cache (C2C) support for faster transfer
* Hugging Face Transformers integration
* Fully open-source (CC BY-NC-SA 4.0)

**Reference DOI:** [10.5281/zenodo.17547016](https://doi.org/10.5281/zenodo.17547016)

![alt](https://antiparty.co/wp-content/uploads/2025/11/aisleep-gitsocial.png)

## 📘#  Getting Started

**Installation**

git clone https://github.com/electricwolfemarshmallowhypertext/ai-sleep.git
cd ai-sleep
pip install -e .

**For Hugging Face integration:**

pip install -e ".[huggingface]"

**Quick Demo**

from ai_sleep import AISleepController, SleepTrigger
from ai_sleep.model_state import SleepMode

controller = AISleepController(model_id="gpt-neo-125M", enable_monitoring=True)
controller.configure_light_sleep(duration=300)
controller.configure_deep_sleep(duration=1800)
controller.initiate_sleep(trigger=SleepTrigger.MANUAL, mode=SleepMode.LIGHT_SLEEP)
controller.wake_up()
print(controller.get_sleep_statistics())

## 🧩 Architecture

* AISleepController (Component) | Orchestrates light/deep sleep modes (Purpose)
* SleepTrigger (Component) | Handles contextual or manual sleep activation (Purpose)
* C2CFuser (Component) | Performs cross-model KV-cache fusion (Purpose)
* HFCacheExtractor (Component) | Extracts attention cache from Hugging Face models (Purpose)
* convert_kvcache_to_pkv (Component) | Normalizes cache for interoperability (Purpose)

## 🧪 Testing

python -m unittest discover -s tests -p "test_*.py" -v

## 🔐 License

Creative Commons Attribution – NonCommercial – ShareAlike 4.0
© Electric Wolfe Marshmallow Hypertext / Antiparty, Inc.