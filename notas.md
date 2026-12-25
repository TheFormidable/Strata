Motor `strata` y app de escritorio. Código: rama `mac-intel-cuda-64056e7d`.

Para Mac Intel (macOS 15, AVX2) con GPU NVIDIA RTX 50 y el driver [xnu-nvg](https://github.com/TheFormidable/xnu-nvg), experimental. **Versión previa**, probada solo en una RTX 5050 de 8 GB. No lleva bibliotecas de NVIDIA ni modelos: el instalador descarga las bibliotecas de NVIDIA.

**Probado:** el paquete del motor genera texto (Qwen4-35B, 43 a 45 t/s).

**No verificado:** la app `intel-app.tar.gz` (su instalación y la generación de texto desde ella) y la instalación desde cero.
