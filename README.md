<html lang="bn"><head><style>
        @import url(https://fonts.googleapis.com/css?family=Google+Sans+Text);
        html {
          font-family: 'Google Sans Text', 'Google Sans';
          font-size: 14px;
          color-scheme: dark;
          background: light-dark(white, black);
          color: light-dark(black, white);
        }
        </style>
        
        <script type="importmap">{"imports":{"@modelcontextprotocol/sdk/":"https://esm.sh/@modelcontextprotocol/sdk/dist/esm/","https://esm.sh/@modelcontextprotocol/sdk@^1.11.0/es2022/":"https://esm.sh/@modelcontextprotocol/sdk@^1.11.0/es2022/dist/esm/","https://esm.sh/@modelcontextprotocol/sdk@^1.11.0/client/index?target=es2022":"https://esm.sh/@modelcontextprotocol/sdk@^1.11.0/dist/esm/client/index?target=es2022","https://esm.sh/@modelcontextprotocol/sdk@^1.11.0/types?target=es2022":"https://esm.sh/@modelcontextprotocol/sdk@^1.11.0/dist/esm/types?target=es2022","react":"https://esm.sh/react@^19.2.4","react-dom/":"https://esm.sh/react-dom@^19.2.4/","react/":"https://esm.sh/react@^19.2.4/","@google/genai":"https://esm.sh/@google/genai@^1.38.0","jszip":"https://esm.sh/jszip@3.10.1","@/index":"data:application/javascript;base64,aW1wb3J0IHsganN4IGFzIF9qc3ggfSBmcm9tICJyZWFjdC9qc3gtcnVudGltZSI7CmltcG9ydCBSZWFjdCBmcm9tICdyZWFjdCc7CmltcG9ydCBSZWFjdERPTSBmcm9tICdyZWFjdC1kb20vY2xpZW50JzsKaW1wb3J0IEFwcCBmcm9tICdAL0FwcCc7CmNvbnN0IHJvb3RFbGVtZW50ID0gZG9jdW1lbnQuZ2V0RWxlbWVudEJ5SWQoJ3Jvb3QnKTsKaWYgKCFyb290RWxlbWVudCkgewogICAgdGhyb3cgbmV3IEVycm9yKCJDb3VsZCBub3QgZmluZCByb290IGVsZW1lbnQgdG8gbW91bnQgdG8iKTsKfQpjb25zdCByb290ID0gUmVhY3RET00uY3JlYXRlUm9vdChyb290RWxlbWVudCk7CnJvb3QucmVuZGVyKF9qc3goUmVhY3QuU3RyaWN0TW9kZSwgeyBjaGlsZHJlbjogX2pzeChBcHAsIHt9KSB9KSk7Cg==","@":"data:application/javascript;base64,aW1wb3J0IHsganN4IGFzIF9qc3ggfSBmcm9tICJyZWFjdC9qc3gtcnVudGltZSI7CmltcG9ydCBSZWFjdCBmcm9tICdyZWFjdCc7CmltcG9ydCBSZWFjdERPTSBmcm9tICdyZWFjdC1kb20vY2xpZW50JzsKaW1wb3J0IEFwcCBmcm9tICdAL0FwcCc7CmNvbnN0IHJvb3RFbGVtZW50ID0gZG9jdW1lbnQuZ2V0RWxlbWVudEJ5SWQoJ3Jvb3QnKTsKaWYgKCFyb290RWxlbWVudCkgewogICAgdGhyb3cgbmV3IEVycm9yKCJDb3VsZCBub3QgZmluZCByb290IGVsZW1lbnQgdG8gbW91bnQgdG8iKTsKfQpjb25zdCByb290ID0gUmVhY3RET00uY3JlYXRlUm9vdChyb290RWxlbWVudCk7CnJvb3QucmVuZGVyKF9qc3goUmVhY3QuU3RyaWN0TW9kZSwgeyBjaGlsZHJlbjogX2pzeChBcHAsIHt9KSB9KSk7Cg==","@/types":"data:application/javascript;base64,ZXhwb3J0IHZhciBWb2ljZVR5cGU7CihmdW5jdGlvbiAoVm9pY2VUeXBlKSB7CiAgICBWb2ljZVR5cGVbIkZFTUFMRSJdID0gIktvcmUiOwogICAgVm9pY2VUeXBlWyJDSElMRCJdID0gIlB1Y2siOwogICAgVm9pY2VUeXBlWyJPTERfTUFOIl0gPSAiQ2hhcm9uIjsKICAgIFZvaWNlVHlwZVsiWU9VTkdfTUFMRSJdID0gIlplcGh5ciI7Cn0pKFZvaWNlVHlwZSB8fCAoVm9pY2VUeXBlID0ge30pKTsK","@/constants":"data:application/javascript;base64,aW1wb3J0IHsgVm9pY2VUeXBlIH0gZnJvbSAnQC90eXBlcyc7CmV4cG9ydCBjb25zdCBWT0lDRV9PUFRJT05TID0gWwogICAgewogICAgICAgIGlkOiBWb2ljZVR5cGUuRkVNQUxFLAogICAgICAgIGxhYmVsOiAn4Kau4KeH4Kef4KeHICjgp6fgp64g4Kas4Kab4KawKScsCiAgICAgICAgZGVzY3JpcHRpb246ICfgpq7gpr/gprfgp43gpp/gpr8g4KaTIOCmneCmsOCmneCmsOCnhyDgpqjgpr7gprDgp4Ag4KaV4Kaj4KeN4KagJywKICAgICAgICBpY29uOiAn8J+RpycKICAgIH0sCiAgICB7CiAgICAgICAgaWQ6IFZvaWNlVHlwZS5ZT1VOR19NQUxFLAogICAgICAgIGxhYmVsOiAn4Kab4KeH4Kay4KeHICjgp6fgp64g4Kas4Kab4KawKScsCiAgICAgICAgZGVzY3JpcHRpb246ICfgprjgp43gpq7gpr7gprDgp43gpp8g4KaTIOCmrOCmsuCmv+Cmt+CnjeCmoCDgpqrgp4HgprDgp4Hgprcg4KaV4Kaj4KeN4KagJywKICAgICAgICBpY29uOiAn8J+RsScKICAgIH0sCiAgICB7CiAgICAgICAgaWQ6IFZvaWNlVHlwZS5DSElMRCwKICAgICAgICBsYWJlbDogJ+CmrOCmvuCmmuCnjeCmmuCmviDgpqrgp4vgprLgpr7gpqrgpr7gpqgnLAogICAgICAgIGRlc2NyaXB0aW9uOiAn4KaG4Kam4KeB4Kaw4KeHIOCmkyDgppvgp4vgpp8g4Kas4Ka+4Kaa4KeN4Kaa4Ka+4KawIOCmleCmo+CnjeCmoCcsCiAgICAgICAgaWNvbjogJ/CfkbYnCiAgICB9LAogICAgewogICAgICAgIGlkOiBWb2ljZVR5cGUuT0xEX01BTiwKICAgICAgICBsYWJlbDogJ+CmrOCnn+CmuOCnjeCmlSDgpq7gp4HgprDgp4Hgpqzgp43gpqzgpr8nLAogICAgICAgIGRlc2NyaXB0aW9uOiAn4KaX4Kau4KeN4Kat4KeA4KawIOCmkyDgpoXgpq3gpr/gppzgp43gpp4g4Kaq4KeN4Kaw4Kas4KeA4KajIOCmleCmo+CnjeCmoCcsCiAgICAgICAgaWNvbjogJ/CfkbQnCiAgICB9Cl07CmV4cG9ydCBjb25zdCBTQU1QTEVfUkFURSA9IDI0MDAwOwo=","@/utils/audioUtils":"data:application/javascript;base64,ZXhwb3J0IGZ1bmN0aW9uIGRlY29kZUJhc2U2NChiYXNlNjQpIHsKICAgIGNvbnN0IGJpbmFyeVN0cmluZyA9IGF0b2IoYmFzZTY0KTsKICAgIGNvbnN0IGJ5dGVzID0gbmV3IFVpbnQ4QXJyYXkoYmluYXJ5U3RyaW5nLmxlbmd0aCk7CiAgICBmb3IgKGxldCBpID0gMDsgaSA8IGJpbmFyeVN0cmluZy5sZW5ndGg7IGkrKykgewogICAgICAgIGJ5dGVzW2ldID0gYmluYXJ5U3RyaW5nLmNoYXJDb2RlQXQoaSk7CiAgICB9CiAgICByZXR1cm4gYnl0ZXM7Cn0KZXhwb3J0IGFzeW5jIGZ1bmN0aW9uIGRlY29kZUF1ZGlvRGF0YShkYXRhLCBjdHgsIHNhbXBsZVJhdGUsIG51bUNoYW5uZWxzID0gMSkgewogICAgY29uc3QgZGF0YUludDE2ID0gbmV3IEludDE2QXJyYXkoZGF0YS5idWZmZXIpOwogICAgY29uc3QgZnJhbWVDb3VudCA9IGRhdGFJbnQxNi5sZW5ndGggLyBudW1DaGFubmVsczsKICAgIGNvbnN0IGJ1ZmZlciA9IGN0eC5jcmVhdGVCdWZmZXIobnVtQ2hhbm5lbHMsIGZyYW1lQ291bnQsIHNhbXBsZVJhdGUpOwogICAgZm9yIChsZXQgY2hhbm5lbCA9IDA7IGNoYW5uZWwgPCBudW1DaGFubmVsczsgY2hhbm5lbCsrKSB7CiAgICAgICAgY29uc3QgY2hhbm5lbERhdGEgPSBidWZmZXIuZ2V0Q2hhbm5lbERhdGEoY2hhbm5lbCk7CiAgICAgICAgZm9yIChsZXQgaSA9IDA7IGkgPCBmcmFtZUNvdW50OyBpKyspIHsKICAgICAgICAgICAgY2hhbm5lbERhdGFbaV0gPSBkYXRhSW50MTZbaSAqIG51bUNoYW5uZWxzICsgY2hhbm5lbF0gLyAzMjc2OC4wOwogICAgICAgIH0KICAgIH0KICAgIHJldHVybiBidWZmZXI7Cn0KZXhwb3J0IGZ1bmN0aW9uIGNyZWF0ZVdhdkJsb2IocGNtRGF0YSwgc2FtcGxlUmF0ZSkgewogICAgY29uc3QgaGVhZGVyID0gbmV3IEFycmF5QnVmZmVyKDQ0KTsKICAgIGNvbnN0IHZpZXcgPSBuZXcgRGF0YVZpZXcoaGVhZGVyKTsKICAgIC8vIFJJRkYgaWRlbnRpZmllcgogICAgd3JpdGVTdHJpbmcodmlldywgMCwgJ1JJRkYnKTsKICAgIC8vIFJJRkYgY2h1bmsgbGVuZ3RoCiAgICB2aWV3LnNldFVpbnQzMig0LCAzNiArIHBjbURhdGEubGVuZ3RoLCB0cnVlKTsKICAgIC8vIFJJRkYgdHlwZQogICAgd3JpdGVTdHJpbmcodmlldywgOCwgJ1dBVkUnKTsKICAgIC8vIGZvcm1hdCBjaHVuayBpZGVudGlmaWVyCiAgICB3cml0ZVN0cmluZyh2aWV3LCAxMiwgJ2ZtdCAnKTsKICAgIC8vIGZvcm1hdCBjaHVuayBsZW5ndGgKICAgIHZpZXcuc2V0VWludDMyKDE2LCAxNiwgdHJ1ZSk7CiAgICAvLyBzYW1wbGUgZm9ybWF0IChyYXcgUENNKQogICAgdmlldy5zZXRVaW50MTYoMjAsIDEsIHRydWUpOwogICAgLy8gY2hhbm5lbCBjb3VudAogICAgdmlldy5zZXRVaW50MTYoMjIsIDEsIHRydWUpOwogICAgLy8gc2FtcGxlIHJhdGUKICAgIHZpZXcuc2V0VWludDMyKDI0LCBzYW1wbGVSYXRlLCB0cnVlKTsKICAgIC8vIGJ5dGUgcmF0ZSAoc2FtcGxlIHJhdGUgKiBibG9jayBhbGlnbikKICAgIHZpZXcuc2V0VWludDMyKDI4LCBzYW1wbGVSYXRlICogMiwgdHJ1ZSk7CiAgICAvLyBibG9jayBhbGlnbiAoY2hhbm5lbCBjb3VudCAqIGJ5dGVzIHBlciBzYW1wbGUpCiAgICB2aWV3LnNldFVpbnQxNigzMiwgMiwgdHJ1ZSk7CiAgICAvLyBiaXRzIHBlciBzYW1wbGUKICAgIHZpZXcuc2V0VWludDE2KDM0LCAxNiwgdHJ1ZSk7CiAgICAvLyBkYXRhIGNodW5rIGlkZW50aWZpZXIKICAgIHdyaXRlU3RyaW5nKHZpZXcsIDM2LCAnZGF0YScpOwogICAgLy8gZGF0YSBjaHVuayBsZW5ndGgKICAgIHZpZXcuc2V0VWludDMyKDQwLCBwY21EYXRhLmxlbmd0aCwgdHJ1ZSk7CiAgICByZXR1cm4gbmV3IEJsb2IoW2hlYWRlciwgcGNtRGF0YV0sIHsgdHlwZTogJ2F1ZGlvL3dhdicgfSk7Cn0KZnVuY3Rpb24gd3JpdGVTdHJpbmcodmlldywgb2Zmc2V0LCBzdHJpbmcpIHsKICAgIGZvciAobGV0IGkgPSAwOyBpIDwgc3RyaW5nLmxlbmd0aDsgaSsrKSB7CiAgICAgICAgdmlldy5zZXRVaW50OChvZmZzZXQgKyBpLCBzdHJpbmcuY2hhckNvZGVBdChpKSk7CiAgICB9Cn0K","@/services/geminiService":"data:application/javascript;base64,aW1wb3J0IHsgR29vZ2xlR2VuQUksIE1vZGFsaXR5IH0gZnJvbSAiQGdvb2dsZS9nZW5haSI7CmNvbnN0IEFQSV9LRVkgPSBwcm9jZXNzLmVudi5BUElfS0VZIHx8ICIiOwpleHBvcnQgY29uc3QgZXhwYW5kQmVuZ2FsaVRleHQgPSBhc3luYyAodGV4dCkgPT4gewogICAgY29uc3QgYWkgPSBuZXcgR29vZ2xlR2VuQUkoeyBhcGlLZXk6IEFQSV9LRVkgfSk7CiAgICBjb25zdCByZXNwb25zZSA9IGF3YWl0IGFpLm1vZGVscy5nZW5lcmF0ZUNvbnRlbnQoewogICAgICAgIG1vZGVsOiAnZ2VtaW5pLTMtZmxhc2gtcHJldmlldycsCiAgICAgICAgY29udGVudHM6IGDgpobgpqrgpqjgpr8g4KaP4KaV4Kac4KaoIOCmpuCmleCnjeCmtyDgpo/gpqzgpoIg4Ka44KeD4Kac4Kao4Ka24KeA4KayIOCmrOCmvuCmmeCmvuCmsuCmvyDgprLgp4fgppbgppXgpaQg4Kas4KeN4Kav4Kas4Ka54Ka+4Kaw4KaV4Ka+4Kaw4KeA4KawIOCmpuCnh+Cmk+Cnn+CmviDgpo/gpocg4Kab4KeL4KafIOCmreCmvuCmrOCmqOCmviDgpqzgpr4g4KaV4Kal4Ka+4Kaf4Ka/4KaV4KeHIOCmj+CmleCmn+CmvyDgpqzgpr/gprjgp43gpqTgpr7gprDgpr/gpqQsIOCmhuCmleCmsOCnjeCmt+Cmo+CngOCnnyDgpo/gpqzgpoIg4Kaq4KeN4Kaw4Ka+4Kaj4Kas4Kao4KeN4KakIOCmrOCnnCDgppfgprLgp43gpqog4Kas4Ka+IOCmheCmqOCngeCmmuCnjeCmm+Cnh+CmpuCnhyDgprDgp4Lgpqrgpr7gpqjgp43gpqTgprAg4KaV4Kaw4KeB4Kao4KWkIOCmsuCnh+CmluCmvuCmsCDgpq7gpqfgp43gpq/gp4cg4KaG4Kas4KeH4KaXIOCmj+CmrOCmgiDgppfgpq3gp4DgprDgpqTgpr4g4Kar4KeB4Kaf4Ka/4Kef4KeHIOCmpOCngeCmsuCmrOCnh+CmqCDgpq/gp4fgpqgg4Ka44KeH4Kaf4Ka/IOCmquCnnOCmpOCnhyDgpoXgpqjgp4fgppUg4Kat4Ka+4Kay4KeLIOCmsuCmvuCml+Cnh+ClpCDgpq7gp4LgprIg4Kat4Ka+4KasIOCmrOCmnOCmvuCnnyDgprDgp4fgppbgp4cg4Kay4KeH4KaW4Ka+4Kaf4Ka/4KaV4KeHIOCmr+CmpOCmn+CmviDgprjgpq7gp43gpq3gpqwg4Kas4Ka/4Ka44KeN4Kak4Ka+4Kaw4Ka/4KakIOCmj+CmrOCmgiDgprjgp4Hgpqjgp43gpqbgprAg4KaV4Kaw4KeHIOCmsuCmv+CmluCngeCmqDogIiR7dGV4dH0iYCwKICAgICAgICBjb25maWc6IHsKICAgICAgICAgICAgdGVtcGVyYXR1cmU6IDAuOCwgLy8gU2xpZ2h0bHkgaGlnaGVyIGZvciBtb3JlIGNyZWF0aXZpdHkKICAgICAgICAgICAgdG9wUDogMC45LAogICAgICAgICAgICBtYXhPdXRwdXRUb2tlbnM6IDIwNDgsIC8vIEluY3JlYXNlZCBzaWduaWZpY2FudGx5IGZvciBsb25nIHN0b3JpZXMKICAgICAgICB9LAogICAgfSk7CiAgICByZXR1cm4gcmVzcG9uc2UudGV4dCB8fCB0ZXh0Owp9OwpleHBvcnQgY29uc3QgZ2VuZXJhdGVTcGVlY2ggPSBhc3luYyAodGV4dCwgdm9pY2UpID0+IHsKICAgIGNvbnN0IGFpID0gbmV3IEdvb2dsZUdlbkFJKHsgYXBpS2V5OiBBUElfS0VZIH0pOwogICAgY29uc3QgcmVzcG9uc2UgPSBhd2FpdCBhaS5tb2RlbHMuZ2VuZXJhdGVDb250ZW50KHsKICAgICAgICBtb2RlbDogImdlbWluaS0yLjUtZmxhc2gtcHJldmlldy10dHMiLAogICAgICAgIGNvbnRlbnRzOiBbeyBwYXJ0czogW3sgdGV4dCB9XSB9XSwKICAgICAgICBjb25maWc6IHsKICAgICAgICAgICAgcmVzcG9uc2VNb2RhbGl0aWVzOiBbTW9kYWxpdHkuQVVESU9dLAogICAgICAgICAgICBzcGVlY2hDb25maWc6IHsKICAgICAgICAgICAgICAgIHZvaWNlQ29uZmlnOiB7CiAgICAgICAgICAgICAgICAgICAgcHJlYnVpbHRWb2ljZUNvbmZpZzogeyB2b2ljZU5hbWU6IHZvaWNlIH0sCiAgICAgICAgICAgICAgICB9LAogICAgICAgICAgICB9LAogICAgICAgIH0sCiAgICB9KTsKICAgIGNvbnN0IGJhc2U2NEF1ZGlvID0gcmVzcG9uc2UuY2FuZGlkYXRlcz8uWzBdPy5jb250ZW50Py5wYXJ0cz8uWzBdPy5pbmxpbmVEYXRhPy5kYXRhOwogICAgaWYgKCFiYXNlNjRBdWRpbykgewogICAgICAgIHRocm93IG5ldyBFcnJvcigiRmFpbGVkIHRvIGdlbmVyYXRlIGF1ZGlvIGRhdGEiKTsKICAgIH0KICAgIHJldHVybiBiYXNlNjRBdWRpbzsKfTsK","@/App":"data:application/javascript;base64,aW1wb3J0IHsganN4IGFzIF9qc3gsIGpzeHMgYXMgX2pzeHMsIEZyYWdtZW50IGFzIF9GcmFnbWVudCB9IGZyb20gInJlYWN0L2pzeC1ydW50aW1lIjsKaW1wb3J0IFJlYWN0LCB7IHVzZVN0YXRlLCB1c2VSZWYsIHVzZUVmZmVjdCB9IGZyb20gJ3JlYWN0JzsKaW1wb3J0IHsgZXhwYW5kQmVuZ2FsaVRleHQsIGdlbmVyYXRlU3BlZWNoIH0gZnJvbSAnQC9zZXJ2aWNlcy9nZW1pbmlTZXJ2aWNlJzsKaW1wb3J0IHsgVk9JQ0VfT1BUSU9OUywgU0FNUExFX1JBVEUgfSBmcm9tICdAL2NvbnN0YW50cyc7CmltcG9ydCB7IFZvaWNlVHlwZSB9IGZyb20gJ0AvdHlwZXMnOwppbXBvcnQgeyBkZWNvZGVCYXNlNjQsIGNyZWF0ZVdhdkJsb2IgfSBmcm9tICdAL3V0aWxzL2F1ZGlvVXRpbHMnOwppbXBvcnQgSlNaaXAgZnJvbSAnanN6aXAnOwpjb25zdCBBcHAgPSAoKSA9PiB7CiAgICBjb25zdCBbaW5wdXRUZXh0LCBzZXRJbnB1dFRleHRdID0gdXNlU3RhdGUoJycpOwogICAgY29uc3QgW3NlbGVjdGVkVm9pY2UsIHNldFNlbGVjdGVkVm9pY2VdID0gdXNlU3RhdGUoVm9pY2VUeXBlLkZFTUFMRSk7CiAgICBjb25zdCBbaXNQcm9jZXNzaW5nLCBzZXRJc1Byb2Nlc3NpbmddID0gdXNlU3RhdGUoZmFsc2UpOwogICAgY29uc3QgW3RpbWVyLCBzZXRUaW1lcl0gPSB1c2VTdGF0ZSgwKTsKICAgIGNvbnN0IFtleHBhbmRlZFRleHQsIHNldEV4cGFuZGVkVGV4dF0gPSB1c2VTdGF0ZSgnJyk7CiAgICBjb25zdCBbYXVkaW9VcmwsIHNldEF1ZGlvVXJsXSA9IHVzZVN0YXRlKG51bGwpOwogICAgY29uc3QgW2Vycm9yLCBzZXRFcnJvcl0gPSB1c2VTdGF0ZShudWxsKTsKICAgIGNvbnN0IFtpc0V4cG9ydGluZywgc2V0SXNFeHBvcnRpbmddID0gdXNlU3RhdGUoZmFsc2UpOwogICAgY29uc3QgYXVkaW9SZWYgPSB1c2VSZWYobnVsbCk7CiAgICBjb25zdCB0aW1lclJlZiA9IHVzZVJlZihudWxsKTsKICAgIHVzZUVmZmVjdCgoKSA9PiB7CiAgICAgICAgaWYgKGlzUHJvY2Vzc2luZykgewogICAgICAgICAgICB0aW1lclJlZi5jdXJyZW50ID0gd2luZG93LnNldEludGVydmFsKCgpID0+IHsKICAgICAgICAgICAgICAgIHNldFRpbWVyKHByZXYgPT4gcHJldiArIDAuMSk7CiAgICAgICAgICAgIH0sIDEwMCk7CiAgICAgICAgfQogICAgICAgIGVsc2UgewogICAgICAgICAgICBpZiAodGltZXJSZWYuY3VycmVudCkKICAgICAgICAgICAgICAgIGNsZWFySW50ZXJ2YWwodGltZXJSZWYuY3VycmVudCk7CiAgICAgICAgfQogICAgICAgIHJldHVybiAoKSA9PiB7CiAgICAgICAgICAgIGlmICh0aW1lclJlZi5jdXJyZW50KQogICAgICAgICAgICAgICAgY2xlYXJJbnRlcnZhbCh0aW1lclJlZi5jdXJyZW50KTsKICAgICAgICB9OwogICAgfSwgW2lzUHJvY2Vzc2luZ10pOwogICAgY29uc3QgaGFuZGxlUHJvY2VzcyA9IGFzeW5jICgpID0+IHsKICAgICAgICBpZiAoIWlucHV0VGV4dC50cmltKCkpIHsKICAgICAgICAgICAgc2V0RXJyb3IoJ+CmpuCnn+CmviDgppXgprDgp4cg4KaV4Ka/4Kab4KeBIOCmsuCmv+CmluCngeCmqCEnKTsKICAgICAgICAgICAgcmV0dXJuOwogICAgICAgIH0KICAgICAgICBzZXRFcnJvcihudWxsKTsKICAgICAgICBzZXRJc1Byb2Nlc3NpbmcodHJ1ZSk7CiAgICAgICAgc2V0VGltZXIoMCk7CiAgICAgICAgc2V0QXVkaW9VcmwobnVsbCk7CiAgICAgICAgc2V0RXhwYW5kZWRUZXh0KCcnKTsKICAgICAgICB0cnkgewogICAgICAgICAgICBjb25zdCBmdWxsVGV4dCA9IGF3YWl0IGV4cGFuZEJlbmdhbGlUZXh0KGlucHV0VGV4dCk7CiAgICAgICAgICAgIHNldEV4cGFuZGVkVGV4dChmdWxsVGV4dCk7CiAgICAgICAgICAgIGNvbnN0IGJhc2U2NEF1ZGlvID0gYXdhaXQgZ2VuZXJhdGVTcGVlY2goZnVsbFRleHQsIHNlbGVjdGVkVm9pY2UpOwogICAgICAgICAgICBjb25zdCBwY21EYXRhID0gZGVjb2RlQmFzZTY0KGJhc2U2NEF1ZGlvKTsKICAgICAgICAgICAgY29uc3Qgd2F2QmxvYiA9IGNyZWF0ZVdhdkJsb2IocGNtRGF0YSwgU0FNUExFX1JBVEUpOwogICAgICAgICAgICBjb25zdCB1cmwgPSBVUkwuY3JlYXRlT2JqZWN0VVJMKHdhdkJsb2IpOwogICAgICAgICAgICBzZXRBdWRpb1VybCh1cmwpOwogICAgICAgIH0KICAgICAgICBjYXRjaCAoZXJyKSB7CiAgICAgICAgICAgIGNvbnNvbGUuZXJyb3IoZXJyKTsKICAgICAgICAgICAgc2V0RXJyb3IoJ+CmpuCngeCmg+CmluCmv+CmpCwg4KaV4KeL4Kao4KeLIOCmj+CmleCmn+CmvyDgprjgpq7gprjgp43gpq/gpr4g4Ka54Kef4KeH4Kab4KeH4KWkIOCmhuCmrOCmvuCmsCDgpprgp4fgprfgp43gpp/gpr4g4KaV4Kaw4KeB4Kao4KWkJyk7CiAgICAgICAgfQogICAgICAgIGZpbmFsbHkgewogICAgICAgICAgICBzZXRJc1Byb2Nlc3NpbmcoZmFsc2UpOwogICAgICAgIH0KICAgIH07CiAgICBjb25zdCBoYW5kbGVFeHBvcnRGdWxsUHJvamVjdCA9IGFzeW5jICgpID0+IHsKICAgICAgICBzZXRJc0V4cG9ydGluZyh0cnVlKTsKICAgICAgICB0cnkgewogICAgICAgICAgICBjb25zdCB6aXAgPSBuZXcgSlNaaXAoKTsKICAgICAgICAgICAgLy8gUHJvamVjdCBTdHJ1Y3R1cmUgJiBDb250ZW50IChIYXJkY29kZWQgZm9yIGV4cG9ydCkKICAgICAgICAgICAgemlwLmZpbGUoImluZGV4Lmh0bWwiLCBkb2N1bWVudC5kb2N1bWVudEVsZW1lbnQub3V0ZXJIVE1MKTsKICAgICAgICAgICAgemlwLmZpbGUoIm1ldGFkYXRhLmpzb24iLCBKU09OLnN0cmluZ2lmeSh7CiAgICAgICAgICAgICAgICAibmFtZSI6ICJLYW50aG9MaXBpIFBybyIsCiAgICAgICAgICAgICAgICAiZGVzY3JpcHRpb24iOiAiRnVsbCBCZW5nYWxpIEFJIFZvaWNlICYgU3RvcnkgV3JpdGVyIgogICAgICAgICAgICB9LCBudWxsLCAyKSk7CiAgICAgICAgICAgIC8vIEFkZGluZyBpbmRpdmlkdWFsIHNvdXJjZSBmaWxlcwogICAgICAgICAgICB6aXAuZmlsZSgidHlwZXMudHMiLCBgZXhwb3J0IGVudW0gVm9pY2VUeXBlIHsgRkVNQUxFID0gJ0tvcmUnLCBDSElMRCA9ICdQdWNrJywgT0xEX01BTiA9ICdDaGFyb24nLCBZT1VOR19NQUxFID0gJ1plcGh5cicgfWApOwogICAgICAgICAgICB6aXAuZmlsZSgiY29uc3RhbnRzLnRzeCIsIGBleHBvcnQgY29uc3QgU0FNUExFX1JBVEUgPSAyNDAwMDsgLy8gVm9pY2Ugb3B0aW9ucyBhcmUgaW4gdGhlIFVJYCk7CiAgICAgICAgICAgIGNvbnN0IHV0aWxzRm9sZGVyID0gemlwLmZvbGRlcigidXRpbHMiKTsKICAgICAgICAgICAgdXRpbHNGb2xkZXI/LmZpbGUoImF1ZGlvVXRpbHMudHMiLCAiLy8gU3RhbmRhcmQgV0FWIGFuZCBCYXNlNjQgVXRpbGl0aWVzIGluY2x1ZGVkIGluIHRoZSBwcm9qZWN0Iik7CiAgICAgICAgICAgIGNvbnN0IHNlcnZpY2VzRm9sZGVyID0gemlwLmZvbGRlcigic2VydmljZXMiKTsKICAgICAgICAgICAgc2VydmljZXNGb2xkZXI/LmZpbGUoImdlbWluaVNlcnZpY2UudHMiLCAiLy8gR2VtaW5pIEFJIEludGVncmF0aW9uIGxvZ2ljIGZvciBCZW5nYWxpIEV4cGFuc2lvbiBhbmQgVFRTIik7CiAgICAgICAgICAgIHppcC5maWxlKCJSRUFETUUubWQiLCBgIyDgppXgpqPgp43gpqDgprLgpr/gpqrgpr8g4Kaq4KeN4Kaw4KeLIChLYW50aG9MaXBpIFBybylcblxu4KaP4KaHIOCmquCnjeCmsOCmnOCnh+CmleCnjeCmn+Cmn+CmvyDgpqzgp43gpq/gpqzgprngpr7gprAg4KaV4Kaw4KeHIOCmhuCmquCmqOCmvyDgppvgp4vgpp8g4Kas4Ka+4KaC4Kay4Ka+IOCmn+Cnh+CmleCnjeCmuOCmnyDgpqXgp4fgppXgp4cg4Kas4KecIOCml+CmsuCnjeCmqiDgpo/gpqzgpoIg4Kat4Kef4KeH4Ka4IOCmnOCnh+CmqOCmvuCmsOCnh+CmnyDgppXgprDgpqTgp4cg4Kaq4Ka+4Kaw4Kas4KeH4Kao4KWkXG5cbiMjIOCmq+CmvuCmh+CmsuCmuOCmruCnguCmuTpcbi0gQXBwLnRzeDog4Kau4KeC4KayIOCmsuCmnOCmv+CmlVxuLSBzZXJ2aWNlcy86IEFJIOCmleCmvuCmqOCnh+CmleCmtuCmqFxuLSB1dGlscy86IOCmheCmoeCmv+CmkyDgpqrgp43gprDgprjgp4fgprjgpr/gpoJgKTsKICAgICAgICAgICAgY29uc3QgY29udGVudCA9IGF3YWl0IHppcC5nZW5lcmF0ZUFzeW5jKHsgdHlwZTogImJsb2IiIH0pOwogICAgICAgICAgICBjb25zdCB1cmwgPSBVUkwuY3JlYXRlT2JqZWN0VVJMKGNvbnRlbnQpOwogICAgICAgICAgICBjb25zdCBsaW5rID0gZG9jdW1lbnQuY3JlYXRlRWxlbWVudCgnYScpOwogICAgICAgICAgICBsaW5rLmhyZWYgPSB1cmw7CiAgICAgICAgICAgIGxpbmsuZG93bmxvYWQgPSAia2FudGhvbGlwaS1mdWxsLXNvdXJjZS1maWxlcy56aXAiOwogICAgICAgICAgICBsaW5rLmNsaWNrKCk7CiAgICAgICAgICAgIFVSTC5yZXZva2VPYmplY3RVUkwodXJsKTsKICAgICAgICB9CiAgICAgICAgY2F0Y2ggKGVycikgewogICAgICAgICAgICBhbGVydCgi4KaP4KaV4KeN4Ka44Kaq4KeL4Kaw4KeN4KafIOCmleCmsOCmpOCnhyDgprjgpq7gprjgp43gpq/gpr4g4Ka54Kef4KeH4Kab4KeH4KWkIik7CiAgICAgICAgfQogICAgICAgIGZpbmFsbHkgewogICAgICAgICAgICBzZXRJc0V4cG9ydGluZyhmYWxzZSk7CiAgICAgICAgfQogICAgfTsKICAgIHJldHVybiAoX2pzeHMoImRpdiIsIHsgY2xhc3NOYW1lOiAibWluLWgtc2NyZWVuIHBiLTEyIGJnLXNsYXRlLTUwIiwgY2hpbGRyZW46IFtfanN4cygibmF2IiwgeyBjbGFzc05hbWU6ICJiZy1bIzBmMTcyYV0gdGV4dC13aGl0ZSBweS01IHB4LTggZmxleCBqdXN0aWZ5LWJldHdlZW4gaXRlbXMtY2VudGVyIHNoYWRvdy14bCBzdGlja3kgdG9wLTAgei01MCIsIGNoaWxkcmVuOiBbX2pzeHMoImRpdiIsIHsgY2xhc3NOYW1lOiAiZmxleCBpdGVtcy1jZW50ZXIgZ2FwLTQiLCBjaGlsZHJlbjogW19qc3goImRpdiIsIHsgY2xhc3NOYW1lOiAiYmctYmx1ZS02MDAgcC0yLjUgcm91bmRlZC0yeGwgcm90YXRlLTMgc2hhZG93LWxnIiwgY2hpbGRyZW46ICJcdUQ4M0NcdURGOTlcdUZFMEYiIH0pLCBfanN4cygiZGl2IiwgeyBjaGlsZHJlbjogW19qc3hzKCJoMSIsIHsgY2xhc3NOYW1lOiAidGV4dC0yeGwgZm9udC1ibGFjayB0cmFja2luZy10aWdodCBsZWFkaW5nLW5vbmUiLCBjaGlsZHJlbjogWyJLQU5USE9MSVBJICIsIF9qc3goInNwYW4iLCB7IGNsYXNzTmFtZTogInRleHQtYmx1ZS01MDAiLCBjaGlsZHJlbjogIlBSTyIgfSldIH0pLCBfanN4KCJwIiwgeyBjbGFzc05hbWU6ICJ0ZXh0LVsxMHB4XSBmb250LWJvbGQgdGV4dC1zbGF0ZS00MDAgdHJhY2tpbmctWzAuMmVtXSBtdC0xIiwgY2hpbGRyZW46ICJBRFZBTkNFRCBCRU5HQUxJIEFJIiB9KV0gfSldIH0pLCBfanN4cygiYnV0dG9uIiwgeyBvbkNsaWNrOiBoYW5kbGVFeHBvcnRGdWxsUHJvamVjdCwgZGlzYWJsZWQ6IGlzRXhwb3J0aW5nLCBjbGFzc05hbWU6ICJncm91cCByZWxhdGl2ZSBmbGV4IGl0ZW1zLWNlbnRlciBnYXAtMiBiZy13aGl0ZSB0ZXh0LXNsYXRlLTkwMCBweC02IHB5LTIuNSByb3VuZGVkLTJ4bCBmb250LWJsYWNrIHRleHQtc20gdHJhbnNpdGlvbi1hbGwgaG92ZXI6YmctYmx1ZS01MCBhY3RpdmU6c2NhbGUtOTUgZGlzYWJsZWQ6b3BhY2l0eS01MCBzaGFkb3ctWzBfMTBweF8yMHB4X3JnYmEoMCwwLDAsMC4xKV0iLCBjaGlsZHJlbjogW19qc3goInNwYW4iLCB7IGNsYXNzTmFtZTogInRleHQtbGcgZ3JvdXAtaG92ZXI6YW5pbWF0ZS1ib3VuY2UiLCBjaGlsZHJlbjogIlx1RDgzRFx1RENDMiIgfSksIGlzRXhwb3J0aW5nID8gJ+CmnOCmv+CmqiDgpqTgp4jgprDgpr8g4Ka54Kaa4KeN4Kab4KeHLi4uJyA6ICfgprjgpqwg4KaV4KeL4KahIOCmoeCmvuCmieCmqOCmsuCni+CmoSddIH0pXSB9KSwgX2pzeCgiZGl2IiwgeyBjbGFzc05hbWU6ICJtYXgtdy03eGwgbXgtYXV0byBweC02IG10LTEyIiwgY2hpbGRyZW46IF9qc3hzKCJkaXYiLCB7IGNsYXNzTmFtZTogImdyaWQgZ3JpZC1jb2xzLTEgbGc6Z3JpZC1jb2xzLTEyIGdhcC0xMCIsIGNoaWxkcmVuOiBbX2pzeCgiZGl2IiwgeyBjbGFzc05hbWU6ICJsZzpjb2wtc3Bhbi03IiwgY2hpbGRyZW46IF9qc3hzKCJkaXYiLCB7IGNsYXNzTmFtZTogImJnLXdoaXRlIHJvdW5kZWQtWzNyZW1dIHAtMTAgc2hhZG93LVswXzMwcHhfNjBweF8tMTVweF9yZ2JhKDAsMCwwLDAuMDUpXSBib3JkZXIgYm9yZGVyLXNsYXRlLTEwMCBoLWZ1bGwiLCBjaGlsZHJlbjogW19qc3hzKCJoZWFkZXIiLCB7IGNsYXNzTmFtZTogIm1iLTgiLCBjaGlsZHJlbjogW19qc3goImgyIiwgeyBjbGFzc05hbWU6ICJ0ZXh0LTR4bCBmb250LWJsYWNrIHRleHQtc2xhdGUtOTAwIG1iLTIiLCBjaGlsZHJlbjogIlx1MDk5N1x1MDlCMlx1MDlDRFx1MDlBQVx1MDlDN1x1MDlCMCBcdTA5QjhcdTA5QzJcdTA5QTRcdTA5Q0RcdTA5QjBcdTA5QUFcdTA5QkVcdTA5QTQgXHUwOTk1XHUwOUIwXHUwOUMxXHUwOUE4IiB9KSwgX2pzeCgicCIsIHsgY2xhc3NOYW1lOiAidGV4dC1zbGF0ZS01MDAgZm9udC1tZWRpdW0iLCBjaGlsZHJlbjogIlx1MDk4Nlx1MDlBQVx1MDlBOFx1MDlCRiBcdTA5QjhcdTA5QkVcdTA5QUVcdTA5QkVcdTA5QThcdTA5Q0RcdTA5QUYgXHUwOUIyXHUwOUJGXHUwOTk2XHUwOUIyXHUwOUM3XHUwOTg3IFx1MDk4Nlx1MDlBRVx1MDlCRVx1MDlBNlx1MDlDN1x1MDlCMCBBSSBcdTA5QjhcdTA5QzdcdTA5OUZcdTA5QkZcdTA5OTVcdTA5QzcgXHUwOThGXHUwOTk1XHUwOTlGXHUwOUJGIFx1MDlBRVx1MDlCOVx1MDlCRVx1MDk5NVx1MDlCRVx1MDlBQ1x1MDlDRFx1MDlBRlx1MDlDNyBcdTA5QjBcdTA5QzJcdTA5QUEgXHUwOUE2XHUwOUM3XHUwOUFDXHUwOUM3XHUwOTY0IiB9KV0gfSksIF9qc3hzKCJkaXYiLCB7IGNsYXNzTmFtZTogInNwYWNlLXktOCIsIGNoaWxkcmVuOiBbX2pzeHMoImRpdiIsIHsgY2xhc3NOYW1lOiAicmVsYXRpdmUiLCBjaGlsZHJlbjogW19qc3goInRleHRhcmVhIiwgeyBjbGFzc05hbWU6ICJ3LWZ1bGwgaC01NiBwLTggdGV4dC14bCBib3JkZXItMiBib3JkZXItc2xhdGUtNTAgcm91bmRlZC1bMnJlbV0gZm9jdXM6cmluZy00IGZvY3VzOnJpbmctYmx1ZS0xMDAgZm9jdXM6Ym9yZGVyLWJsdWUtNTAwIHRyYW5zaXRpb24tYWxsIG91dGxpbmUtbm9uZSByZXNpemUtbm9uZSBiZy1zbGF0ZS01MC81MCB0ZXh0LXNsYXRlLTkwMCBwbGFjZWhvbGRlci1zbGF0ZS0zMDAgZm9udC1tZWRpdW0iLCBwbGFjZWhvbGRlcjogIlx1MDlBRlx1MDlDN1x1MDlBRVx1MDlBODogXHUwOThGXHUwOTk1XHUwOUE2XHUwOUJGXHUwOUE4IFx1MDlBQ1x1MDlDM1x1MDlCN1x1MDlDRFx1MDk5Rlx1MDlCRlx1MDlCMCBcdTA5QUNcdTA5QkZcdTA5OTVcdTA5QzdcdTA5QjJcdTA5QzcgXHUwOUI5XHUwOUEwXHUwOUJFXHUwOUNFIFx1MDlBNlx1MDlDN1x1MDk5Nlx1MDlCRS4uLiIsIHZhbHVlOiBpbnB1dFRleHQsIG9uQ2hhbmdlOiAoZSkgPT4gc2V0SW5wdXRUZXh0KGUudGFyZ2V0LnZhbHVlKSB9KSwgX2pzeHMoImRpdiIsIHsgY2xhc3NOYW1lOiAiYWJzb2x1dGUgYm90dG9tLTYgcmlnaHQtOCB0ZXh0LXhzIGZvbnQtYm9sZCB0ZXh0LXNsYXRlLTMwMCBiZy13aGl0ZSBweC0zIHB5LTEgcm91bmRlZC1mdWxsIHNoYWRvdy1zbSIsIGNoaWxkcmVuOiBbaW5wdXRUZXh0Lmxlbmd0aCwgIiBcdTA5ODVcdTA5OTVcdTA5Q0RcdTA5QjdcdTA5QjAiXSB9KV0gfSksIF9qc3hzKCJkaXYiLCB7IGNoaWxkcmVuOiBbX2pzeHMoImxhYmVsIiwgeyBjbGFzc05hbWU6ICJ0ZXh0LWxnIGZvbnQtYmxhY2sgdGV4dC1zbGF0ZS05MDAgbWItNSBibG9jayBmbGV4IGl0ZW1zLWNlbnRlciBnYXAtMiIsIGNoaWxkcmVuOiBbIlx1MDk5NVx1MDlBM1x1MDlDRFx1MDlBMFx1MDlCOFx1MDlDRFx1MDlBQ1x1MDlCMCBcdTA5QThcdTA5QkZcdTA5QjBcdTA5Q0RcdTA5QUNcdTA5QkVcdTA5OUFcdTA5QTggIiwgX2pzeCgic3BhbiIsIHsgY2xhc3NOYW1lOiAidy0xLjUgaC0xLjUgYmctYmx1ZS01MDAgcm91bmRlZC1mdWxsIiB9KV0gfSksIF9qc3goImRpdiIsIHsgY2xhc3NOYW1lOiAiZ3JpZCBncmlkLWNvbHMtMiBtZDpncmlkLWNvbHMtNCBnYXAtNCIsIGNoaWxkcmVuOiBWT0lDRV9PUFRJT05TLm1hcCgob3B0aW9uKSA9PiAoX2pzeHMoImJ1dHRvbiIsIHsgb25DbGljazogKCkgPT4gc2V0U2VsZWN0ZWRWb2ljZShvcHRpb24uaWQpLCBjbGFzc05hbWU6IGBwLTUgcm91bmRlZC0zeGwgYm9yZGVyLTIgdHJhbnNpdGlvbi1hbGwgZmxleCBmbGV4LWNvbCBpdGVtcy1jZW50ZXIgZ2FwLTMgJHtzZWxlY3RlZFZvaWNlID09PSBvcHRpb24uaWQKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgID8gJ2JvcmRlci1ibHVlLTYwMCBiZy1ibHVlLTYwMCB0ZXh0LXdoaXRlIHNoYWRvdy14bCBzaGFkb3ctYmx1ZS0xMDAgc2NhbGUtMTA1JwogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgOiAnYm9yZGVyLXNsYXRlLTUwIGJnLXNsYXRlLTUwLzUwIGhvdmVyOmJvcmRlci1zbGF0ZS0yMDAgdGV4dC1zbGF0ZS05MDAnfWAsIGNoaWxkcmVuOiBbX2pzeCgic3BhbiIsIHsgY2xhc3NOYW1lOiAidGV4dC00eGwiLCBjaGlsZHJlbjogb3B0aW9uLmljb24gfSksIF9qc3goInAiLCB7IGNsYXNzTmFtZTogImZvbnQtYm9sZCB0ZXh0LXhzIHVwcGVyY2FzZSB0cmFja2luZy13aWRlciIsIGNoaWxkcmVuOiBvcHRpb24ubGFiZWwuc3BsaXQoJyAnKVswXSB9KV0gfSwgb3B0aW9uLmlkKSkpIH0pXSB9KSwgX2pzeCgiYnV0dG9uIiwgeyBvbkNsaWNrOiBoYW5kbGVQcm9jZXNzLCBkaXNhYmxlZDogaXNQcm9jZXNzaW5nIHx8ICFpbnB1dFRleHQudHJpbSgpLCBjbGFzc05hbWU6IGB3LWZ1bGwgcHktNyB0ZXh0LTJ4bCBmb250LWJsYWNrIHRleHQtd2hpdGUgcm91bmRlZC1bMnJlbV0gc2hhZG93LTJ4bCB0cmFuc2l0aW9uLWFsbCB0cmFuc2Zvcm0gYWN0aXZlOnNjYWxlLTk1IGZsZXggaXRlbXMtY2VudGVyIGp1c3RpZnktY2VudGVyIGdhcC00ICR7aXNQcm9jZXNzaW5nCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICA/ICdiZy1zbGF0ZS0zMDAgY3Vyc29yLW5vdC1hbGxvd2VkJwogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgOiAnYmctZ3JhZGllbnQtdG8tYnIgZnJvbS1ibHVlLTYwMCB0by1pbmRpZ28tNzAwIGhvdmVyOnNoYWRvdy1ibHVlLTIwMCBob3ZlcjotdHJhbnNsYXRlLXktMSd9YCwgY2hpbGRyZW46IGlzUHJvY2Vzc2luZyA/IChfanN4cyhfRnJhZ21lbnQsIHsgY2hpbGRyZW46IFtfanN4KCJkaXYiLCB7IGNsYXNzTmFtZTogInctNiBoLTYgYm9yZGVyLTQgYm9yZGVyLXdoaXRlLzMwIGJvcmRlci10LXdoaXRlIHJvdW5kZWQtZnVsbCBhbmltYXRlLXNwaW4iIH0pLCAiXHUwOUFFXHUwOUNEXHUwOUFGXHUwOUJFXHUwOTlDXHUwOUJGXHUwOTk1IFx1MDk5QVx1MDlCMlx1MDk5Qlx1MDlDNy4uLiAoIiwgdGltZXIudG9GaXhlZCgxKSwgInMpIl0gfSkpIDogKF9qc3goX0ZyYWdtZW50LCB7IGNoaWxkcmVuOiAiXHUwOTk3XHUwOUIyXHUwOUNEXHUwOUFBIFx1MDk5MyBcdTA5QURcdTA5REZcdTA5QzdcdTA5QjggXHUwOUE0XHUwOUM4XHUwOUIwXHUwOUJGIFx1MDk5NVx1MDlCMFx1MDlDMVx1MDlBOCBcdTI3MjgiIH0pKSB9KV0gfSldIH0pIH0pLCBfanN4cygiZGl2IiwgeyBjbGFzc05hbWU6ICJsZzpjb2wtc3Bhbi01IGZsZXggZmxleC1jb2wgZ2FwLTYiLCBjaGlsZHJlbjogWyFleHBhbmRlZFRleHQgJiYgIWF1ZGlvVXJsICYmICFlcnJvciAmJiAoX2pzeHMoImRpdiIsIHsgY2xhc3NOYW1lOiAiZmxleC0xIGJnLWJsdWUtNTAvMzAgcm91bmRlZC1bM3JlbV0gYm9yZGVyLTQgYm9yZGVyLWRhc2hlZCBib3JkZXItYmx1ZS0xMDAgZmxleCBmbGV4LWNvbCBpdGVtcy1jZW50ZXIganVzdGlmeS1jZW50ZXIgcC0xMiB0ZXh0LWNlbnRlciIsIGNoaWxkcmVuOiBbX2pzeCgiZGl2IiwgeyBjbGFzc05hbWU6ICJ3LTI0IGgtMjQgYmctd2hpdGUgcm91bmRlZC1mdWxsIGZsZXggaXRlbXMtY2VudGVyIGp1c3RpZnktY2VudGVyIHRleHQtNHhsIHNoYWRvdy1pbm5lciBtYi02IGFuaW1hdGUtcHVsc2UiLCBjaGlsZHJlbjogIlx1RDgzRVx1RERFMCIgfSksIF9qc3goImgzIiwgeyBjbGFzc05hbWU6ICJ0ZXh0LTJ4bCBmb250LWJsYWNrIHRleHQtYmx1ZS05MDAgbWItMiIsIGNoaWxkcmVuOiAiQUkgXHUwOTlDXHUwOUM3XHUwOUE4XHUwOUJFXHUwOUIwXHUwOUM3XHUwOTlGXHUwOUIwIiB9KSwgX2pzeCgicCIsIHsgY2xhc3NOYW1lOiAidGV4dC1ibHVlLTQwMCBmb250LWJvbGQgbWF4LXcteHMiLCBjaGlsZHJlbjogIlx1MDk4Nlx1MDlBQVx1MDlBOFx1MDlCRVx1MDlCMCBcdTA5QjJcdTA5QzdcdTA5OTZcdTA5QkUgXHUwOUE1XHUwOUM3XHUwOTk1XHUwOUM3IFx1MDk4Nlx1MDlBRVx1MDlCMFx1MDlCRSBcdTA5RTdcdTA5RTYgXHUwOUI4XHUwOUM3XHUwOTk1XHUwOUM3XHUwOUE4XHUwOUNEXHUwOUExXHUwOUM3IFx1MDk4Rlx1MDk5NVx1MDk5Rlx1MDlCRiBcdTA5QUNcdTA5REMgXHUwOTk3XHUwOUIyXHUwOUNEXHUwOUFBIFx1MDk5MyBcdTA5QURcdTA5REZcdTA5QzdcdTA5QjggXHUwOUE0XHUwOUM4XHUwOUIwXHUwOUJGIFx1MDk5NVx1MDlCMFx1MDlDNyBcdTA5QTZcdTA5QzdcdTA5QUNcdTA5NjQiIH0pXSB9KSksIGVycm9yICYmIChfanN4cygiZGl2IiwgeyBjbGFzc05hbWU6ICJwLTggYmctcmVkLTUwIHRleHQtcmVkLTYwMCByb3VuZGVkLTN4bCBib3JkZXIgYm9yZGVyLXJlZC0xMDAgZmxleCBpdGVtcy1jZW50ZXIgZ2FwLTQgZm9udC1ib2xkIiwgY2hpbGRyZW46IFtfanN4KCJzcGFuIiwgeyBjbGFzc05hbWU6ICJ0ZXh0LTJ4bCIsIGNoaWxkcmVuOiAiXHUyNkEwXHVGRTBGIiB9KSwgIiAiLCBlcnJvcl0gfSkpLCBleHBhbmRlZFRleHQgJiYgKF9qc3hzKCJkaXYiLCB7IGNsYXNzTmFtZTogImJnLXdoaXRlIHAtMTAgcm91bmRlZC1bM3JlbV0gc2hhZG93LXhsIGJvcmRlciBib3JkZXItc2xhdGUtMTAwIGFuaW1hdGUtaW4gc2xpZGUtaW4tZnJvbS1yaWdodCBkdXJhdGlvbi03MDAgb3ZlcmZsb3ctaGlkZGVuIHJlbGF0aXZlIiwgY2hpbGRyZW46IFtfanN4KCJkaXYiLCB7IGNsYXNzTmFtZTogImFic29sdXRlIHRvcC0wIHJpZ2h0LTAgcC00IiwgY2hpbGRyZW46IF9qc3goImJ1dHRvbiIsIHsgb25DbGljazogKCkgPT4gewogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgbmF2aWdhdG9yLmNsaXBib2FyZC53cml0ZVRleHQoZXhwYW5kZWRUZXh0KTsKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIGFsZXJ0KCfgprLgp4fgppbgpr7gpp/gpr8g4KaV4Kaq4Ka/IOCmueCnn+Cnh+Cmm+CnhyEnKTsKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgfSwgY2xhc3NOYW1lOiAiYmctc2xhdGUtMTAwIGhvdmVyOmJnLXNsYXRlLTIwMCBwLTIgcm91bmRlZC14bCB0cmFuc2l0aW9uLWNvbG9ycyIsIGNoaWxkcmVuOiAiXHVEODNEXHVEQ0NCIiB9KSB9KSwgX2pzeCgiaDMiLCB7IGNsYXNzTmFtZTogInRleHQtWzEwcHhdIGZvbnQtYmxhY2sgdXBwZXJjYXNlIHRyYWNraW5nLVswLjNlbV0gdGV4dC1ibHVlLTUwMCBtYi02IiwgY2hpbGRyZW46ICJcdTA5OUNcdTA5QzdcdTA5QThcdTA5QkVcdTA5QjBcdTA5QzdcdTA5OUZcdTA5QzdcdTA5QTEgXHUwOUI4XHUwOUNEXHUwOTlGXHUwOUNCXHUwOUIwXHUwOUJGIiB9KSwgX2pzeCgiZGl2IiwgeyBjbGFzc05hbWU6ICJ0ZXh0LXNsYXRlLTgwMCBmb250LW1lZGl1bSBsZWFkaW5nLVsyXSB0ZXh0LWxnIG1heC1oLVs0MDBweF0gb3ZlcmZsb3cteS1hdXRvIHByLTQgc2Nyb2xsYmFyLWhpZGUiLCBjaGlsZHJlbjogZXhwYW5kZWRUZXh0IH0pXSB9KSksIGF1ZGlvVXJsICYmIChfanN4cygiZGl2IiwgeyBjbGFzc05hbWU6ICJiZy1bIzBmMTcyYV0gcC0xMCByb3VuZGVkLVszcmVtXSBzaGFkb3ctMnhsIHRleHQtd2hpdGUgc3BhY2UteS04IGFuaW1hdGUtaW4gem9vbS1pbiBkdXJhdGlvbi01MDAiLCBjaGlsZHJlbjogW19qc3hzKCJkaXYiLCB7IGNsYXNzTmFtZTogImZsZXgganVzdGlmeS1iZXR3ZWVuIGl0ZW1zLWNlbnRlciIsIGNoaWxkcmVuOiBbX2pzeHMoImRpdiIsIHsgY2hpbGRyZW46IFtfanN4KCJoMyIsIHsgY2xhc3NOYW1lOiAidGV4dC0yeGwgZm9udC1ibGFjayIsIGNoaWxkcmVuOiAiXHUwOUI2XHUwOUMxXHUwOUE4XHUwOUMxXHUwOUE4IFx1MDk4Rlx1MDlBQ1x1MDk4MiBcdTA5QTFcdTA5QkVcdTA5ODlcdTA5QThcdTA5QjJcdTA5Q0JcdTA5QTEgXHUwOTk1XHUwOUIwXHUwOUMxXHUwOUE4IiB9KSwgX2pzeHMoInAiLCB7IGNsYXNzTmFtZTogInRleHQtc2xhdGUtNDAwIHRleHQtc20gZm9udC1ib2xkIG10LTEiLCBjaGlsZHJlbjogWyJcdTA5QjhcdTA5QUVcdTA5QUZcdTA5QkMgXHUwOUIyXHUwOUM3XHUwOTk3XHUwOUM3XHUwOTlCXHUwOUM3OiAiLCB0aW1lci50b0ZpeGVkKDEpLCAiIFx1MDlCOFx1MDlDN1x1MDk5NVx1MDlDN1x1MDlBOFx1MDlDRFx1MDlBMSJdIH0pXSB9KSwgX2pzeCgiZGl2IiwgeyBjbGFzc05hbWU6ICJiZy1ibHVlLTYwMCBoLTEwIHctMTAgcm91bmRlZC1mdWxsIGZsZXggaXRlbXMtY2VudGVyIGp1c3RpZnktY2VudGVyIGZvbnQtYmxhY2sgYW5pbWF0ZS1ib3VuY2UiLCBjaGlsZHJlbjogIlx1RDgzQ1x1REZBNyIgfSldIH0pLCBfanN4cygiZGl2IiwgeyBjbGFzc05hbWU6ICJiZy1zbGF0ZS04MDAvNTAgcC02IHJvdW5kZWQtM3hsIGJvcmRlciBib3JkZXItc2xhdGUtNzAwIiwgY2hpbGRyZW46IFtfanN4KCJhdWRpbyIsIHsgcmVmOiBhdWRpb1JlZiwgc3JjOiBhdWRpb1VybCwgY29udHJvbHM6IHRydWUsIGNsYXNzTmFtZTogInctZnVsbCBoLTEwIG1iLTYiIH0pLCBfanN4cygiYnV0dG9uIiwgeyBvbkNsaWNrOiAoKSA9PiB7CiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgY29uc3QgbGluayA9IGRvY3VtZW50LmNyZWF0ZUVsZW1lbnQoJ2EnKTsKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICBsaW5rLmhyZWYgPSBhdWRpb1VybDsKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICBsaW5rLmRvd25sb2FkID0gYHZvaWNlLSR7RGF0ZS5ub3coKX0ud2F2YDsKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICBsaW5rLmNsaWNrKCk7CiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICB9LCBjbGFzc05hbWU6ICJ3LWZ1bGwgYmctYmx1ZS02MDAgaG92ZXI6YmctYmx1ZS03MDAgdGV4dC13aGl0ZSBweS01IHJvdW5kZWQtMnhsIGZvbnQtYmxhY2sgdHJhbnNpdGlvbi1hbGwgZmxleCBpdGVtcy1jZW50ZXIganVzdGlmeS1jZW50ZXIgZ2FwLTMgc2hhZG93LWxnIiwgY2hpbGRyZW46IFtfanN4KCJzcGFuIiwgeyBjaGlsZHJlbjogIlx1RDgzRFx1RENFNSIgfSksICIgXHUwOUFEXHUwOURGXHUwOUM3XHUwOUI4IFx1MDlBMVx1MDlCRVx1MDk4OVx1MDlBOFx1MDlCMlx1MDlDQlx1MDlBMSBcdTA5OTVcdTA5QjBcdTA5QzFcdTA5QTgiXSB9KV0gfSldIH0pKV0gfSldIH0pIH0pLCBfanN4KCJmb290ZXIiLCB7IGNsYXNzTmFtZTogIm10LTE2IHRleHQtY2VudGVyIHBiLTgiLCBjaGlsZHJlbjogX2pzeCgicCIsIHsgY2xhc3NOYW1lOiAidGV4dC1zbGF0ZS00MDAgdGV4dC14cyBmb250LWJvbGQgdXBwZXJjYXNlIHRyYWNraW5nLXdpZGVzdCIsIGNoaWxkcmVuOiAiUG93ZXJlZCBieSBHZW1pbmkgMyBGbGFzaCAmIEthbnRob0xpcGkgQ29yZSIgfSkgfSldIH0pKTsKfTsKZXhwb3J0IGRlZmF1bHQgQXBwOwo="}}</script>
        <script>
          window.APPLET_FILES = ["index.tsx","metadata.json","index.html","types.ts","constants.tsx","utils/audioUtils.ts","services/geminiService.ts","App.tsx"];
          </script>
        <script type="module">
        (() => {
  if (window.self === window.top) {
    // Do not run the shim in the main window, only in iframes.
    return;
  }

  window.API_KEY = 'GEMINI_API_KEY';
  window.GEMINI_API_KEY = 'GEMINI_API_KEY';
  window.process = window.process || {};
  window.process.env = window.process.env || {};
  window.process.env.API_KEY = window.API_KEY;
  window.process.env.GEMINI_API_KEY = window.GEMINI_API_KEY;

  const bootstrapChannel = new Promise((resolve) => {
    window.addEventListener('message', (event) => {
      if (event.origin !== 'https://aistudio.google.com') {
        return;
      }

      if (event.data.type === 'bootstrap') {
        resolve({
          port: event.ports[0],
          urlPatterns:
              event.data.urlPatterns.map((pattern) => new RegExp(pattern)),
        });
      }
    });
  });

  window.aistudio = window.aistudio || {
    handleFullscreenEsc: true,
    getHostUrl: async function() {
      const hostPort = (await bootstrapChannel).port;
      return new Promise((resolve) => {
        const channel = new MessageChannel();
        hostPort.postMessage(
            {type: 'get_host_url'},
            [channel.port2]);
        const port = channel.port1;
        port.onmessage = (message) => {
          resolve(message.data.url);
        };
      });
    },
    hasSelectedApiKey: async function() {
      const hostPort = (await bootstrapChannel).port;
      return new Promise((resolve) => {
        const channel = new MessageChannel();
        hostPort.postMessage(
            {type: 'has_selected_api_key'},
            [channel.port2]);
        const port = channel.port1;
        port.onmessage = (message) => {
          resolve(message.data);
        };
      });
    },
    openSelectKey: async function() {
      const hostPort = (await bootstrapChannel).port;
      const channel = new MessageChannel();
      hostPort.postMessage(
          {type: 'open_select_key'},
          [channel.port2]);
    },
    getModelQuota: async function(model) {
      const hostPort = (await bootstrapChannel).port;
      return new Promise((resolve) => {
        const channel = new MessageChannel();
        hostPort.postMessage(
            {type: 'get_model_quota', model},
            [channel.port2]);
        const port = channel.port1;
        port.onmessage = (message) => {
          resolve(message.data.modelQuota);
        };
      });
    },
  };

  const nativeFetch = window.fetch;

  /**
   * @param {string | URL | Request} resource The resource of the fetch request.
   * @param {RequestInit} options The options of the fetch request.
   * @return {Promise!} The promise of the fetch request.
   */
  async function fetch(resource, options) {
    const config = await bootstrapChannel;

    const request = resource instanceof Request ?
      resource.clone() :
      new Request(resource, options);

    if (!config.urlPatterns.some((pattern) => request.url.match(pattern))) {
      return nativeFetch(resource, options);
    }
    const hostPort = config.port;

    const channel = new MessageChannel();
    const port = channel.port1;
    let bodyBytes;
    const transfer = [channel.port2];
    const parts = [];
    const buffer = await request.arrayBuffer();
    if (buffer.byteLength) {
      bodyBytes = buffer;
      transfer.push(bodyBytes);
    }
    hostPort.postMessage(
        {
          type: 'fetch',
          url: request.url,
          method: request.method,
          headers: [...request.headers.entries()],
          body: bodyBytes,
        },
        transfer);

    let streamController;
    const body = new ReadableStream({
      start(controller) {
        streamController = controller;
      },
    });
    let resolveReceive;
    const receivePromise = new Promise((resolve) => {
      resolveReceive = resolve;
    });
    port.onmessage = (message) => {
      switch (message.data.type) {
        case 'response':
          resolveReceive(new Response(body, {
            status: message.data.status,
            statusText: message.data.statusText,
            headers: new Headers(message.data.headers),
          }));
          break;
        case 'body':
          streamController.enqueue(message.data.data);
          break;
        case 'body_done':
          streamController.close();
          break;
      }
    };
    return receivePromise;
  }

  Object.defineProperty(window, 'fetch', {
    get: function() {
      return fetch;
    },
  });

  // See details in: https://github.com/angular/angular/issues/63064.
  function patchHistoryStateFunctionForAngular(originalFn, baseHref) {
    return (state, unused, url) => {
      if (typeof url === 'string' && !url.startsWith('blob:')) {
        url = baseHref + url;
      }
      return originalFn.apply(window.history, [state, unused, url]);
    };
  }

  if (false) {
    const baseHref = window.location.href;
    window.history.replaceState = patchHistoryStateFunctionForAngular(window.history.replaceState, baseHref);
    window.history.pushState = patchHistoryStateFunctionForAngular(window.history.pushState, baseHref);
  }

  const originalWebSocket = window.WebSocket;
  class ProxiedWebSocket extends EventTarget {
    /**
     * @param {string} url The url of the websocket.
     * @param {Object!} protocols The protocols of the websocket.
     */
    constructor(url, protocols) {
      super();
      this.url = url;
      this.protocols = protocols;

      this.open();
    }

    /** Opens the websocket. */
    async open() {
      const hostPort = (await bootstrapChannel).port;
      const channel = new MessageChannel();
      hostPort.postMessage(
          {type: 'websocket_open', url: this.url, protocols: this.protocols},
          [channel.port2]);
      this.port = channel.port1;
      this.port.onmessage = (message) => {
        if (message.data.type === 'close') {
          const event = new CloseEvent('close', {
            code: message.data.code,
            reason: message.data.reason,
            wasClean: message.data.wasClean,
          });
          if (this.onclose) {
            this.onclose(event);
          }
          this.dispatchEvent(event);
          return;
        } else if (message.data.type === 'open') {
          const event = new Event('open');
          if (this.onopen) {
            this.onopen(event);
          }
          this.dispatchEvent(event);
          return;
        } else if (message.data.type === 'message') {
          let data = message.data.data;
          if (message.data.messageType === 'text' || message.data.messageType === 'message') {
            data = new TextDecoder().decode(data);
          }
          const event = new MessageEvent('message', {
            data,
            type: message.data.messageType,
          });
          if (this.onmessage) {
            this.onmessage(event);
          }
          this.dispatchEvent(event);
          return;
        } else if (message.data.type === 'error') {
          const event = new ErrorEvent('error', {
            message: message.data.message,
          });
          if (this.onerror) {
            this.onerror(event);
          }
          this.dispatchEvent(event);
          return;
        }
        console.error('received unknown message in frame', event.data);
      };
    }
    /**
     * @param {string|ArrayBuffer!} data The data to send.
     */
    send(data) {
      if (typeof data === 'string') {
        this.port.postMessage({type: 'send', data});
      } else {
        this.port.postMessage({type: 'send', data}, [data.buffer]);
      }
    }

    /**
     * @param {number} code The code of the close event.
     * @param {string} reason The reason of the close event.
     */
    close(code, reason) {
      this.port.postMessage({type: 'close', code, reason});
    }
  }

  /**
   * @param {string} url The url of the websocket.
   * @param {Object!} protocols The protocols of the websocket.
   * @return {WebSocket!} The websocket.
   */
  function createWebSocket(url, protocols) {
    // This should come from the bootstrap channel, but we want this to
    // work for the synchronous constructor here.
    if (url.startsWith('wss://generativelanguage.googleapis.com/')) {
      return Reflect.construct(ProxiedWebSocket, [url, protocols]);
    }
    return Reflect.construct(originalWebSocket, [url, protocols]);
  }

  Object.defineProperty(window, 'WebSocket', {
    get: function() {
      return createWebSocket;
    },
  });

  async function instrumentErrorReporting() {
    const errors = [];
    let hostPort;

    function reportError(message) {
      if (!hostPort) {
        errors.push(message);
      } else {
        hostPort.postMessage({type: 'error', message: message}, message);
      }
    }

    function serialize(args) {
      return args.map((a) => {
        if (a instanceof Error || a instanceof ErrorEvent) {
          return a.message;
        }
        if(a instanceof CloseEvent) {
          return {code: a.code, reason: a.reason, wasClean: a.wasClean};
        }
        if( a instanceof Map) {
          return JSON.parse(JSON.stringify([...a.entries()]));
        }
        if( a instanceof Set) {
          return JSON.parse(JSON.stringify([...a.values()]));
        }
        if (a instanceof Object) {
          return JSON.parse(JSON.stringify(a));
        }
        return a;
      });
    }

    const originalConsole = window.console;
    const originalConsoleLog = window.console.log;
    const originalConsoleError = window.console.error;
    const originalConsoleWarn = window.console.warn;
    const originalConsoleDebug = window.console.debug;
    window.console = {
      ...originalConsole,
      log: (message, ...args) => {
        originalConsoleLog.apply(window.console, [message, ...args]);
        const combined = serialize([message, ...args]);
        reportError({type: 'console_log', message: combined });
      },
      debug: (message, ...args) => {
        originalConsoleDebug.apply(window.console, [message, ...args]);
        const combined = serialize([message, ...args]);
        reportError({type: 'console_debug', message: combined });
      },
      error: (message, ...args) => {
        originalConsoleError.apply(window.console, [message, ...args]);
        const combined = serialize([message, ...args]);
        reportError({type: 'console_error', message: combined });
      },
      warn: (message, ...args) => {
        originalConsoleWarn.apply(window.console, [message, ...args]);
        const combined = serialize([message, ...args]);
        reportError({type: 'console_warn', message: combined });
      },
    };

    window.onerror = (message, source, lineno, colno, error) => {
      reportError({type: 'error', message: serialize([message]), source, lineno, colno, error});
    };

    window.onunhandledrejection = (event) => {
      reportError({type: 'unhandledrejection', message: serialize([event.reason])});
    };

    window.alert = (message) => {
      reportError({type: 'alert', message: serialize([message]) });
    };

    hostPort = (await bootstrapChannel).port;
    for(const error of errors) {
      hostPort.postMessage({type: 'error', message: error});
    }
  }

  const availableFiles = new Set(window.APPLET_FILES || []);

  instrumentErrorReporting();

  if (false) {
    const notifyLocationChange = async () => {
      const hostPort = (await bootstrapChannel).port;
      hostPort.postMessage({type: 'locationchange', href: location.href});
    };

    // Send initial state on load.
    notifyLocationChange();

    const originalPushState = history.pushState;
    history.pushState = (...args) => {
      originalPushState.apply(history, args);
      notifyLocationChange();
    };

    const originalReplaceState = history.replaceState;
    history.replaceState = (...args) => {
      originalReplaceState.apply(history, args);
      notifyLocationChange();
    };
    window.addEventListener('popstate', (e) => {
      notifyLocationChange();
    });
  }

  window.addEventListener('hashchange', async (e) =>{
    const config = await bootstrapChannel;
    const hostPort = config.port;
    hostPort.postMessage({type: 'hashchange', hash: window.location.hash});
    if (false) {
      hostPort.postMessage({
        type: 'locationchange',
        href: location.href,
      });
    }
  });

  if (true) {
    const script = document.createElement('script');
    script.src = 'https://cdn.jsdelivr.net/npm/html2canvas-pro';
    script.onload = () => {
      window.addEventListener('message', async (event) => {
        if (event.data?.type === 'capture-screenshot') {
          try {
            const canvas = await html2canvas(document.documentElement, {
              logging: false,
              useCORS: true,
              backgroundColor: null,
              scale: 1,
            });
            const hostPort = (await bootstrapChannel).port;
            hostPort.postMessage(
              {
                type: 'screenshot-result',
                dataUrl: canvas.toDataURL('image/png'),
                requestId: event.data.requestId,
                scrollX: document.body.scrollLeft,
                scrollY: document.body.scrollTop,
              },
            );
          } catch (e) {
            const hostPort = (await bootstrapChannel).port;
            hostPort.postMessage(
              {
                type: 'screenshot-error',
                error: e.message,
                requestId: event.data.requestId,
              });
          }
        }
      });
    };
    document.head.appendChild(script);
  }

  if (false) {
    const MAX_ANCESTOR_LEVEL = 3;
    const MAX_DESCENDANT_LEVEL = 3;

    function getElementSelector(el) {
      if (!el || el.nodeType !== 1) {
        return '';
      }
      const parts = [];
      while(el && el.nodeType === 1 && el.tagName.toLowerCase() !== 'body') {
        let part = el.tagName.toLowerCase();
        if (el.id) {
          part += '#' + CSS.escape(el.id);
        }

        const parent = el.parentElement;
        if (parent) {
          let nth = 1;
          let prev = el.previousElementSibling;
          while(prev) {
            if (prev.tagName === el.tagName) {
              nth++;
            }
            prev = prev.previousElementSibling;
          }
          part += ':nth-of-type(' + nth + ')';
        }

        parts.unshift(part);
        el = el.parentElement;
      }
      return parts.join(' > ');
    }

    function getDomTreeAsString(element, depth, maxDepth) {
      if (!element || element.nodeType !== 1 || depth > maxDepth) {
        return '';
      }
      const tagName = element.tagName.toLowerCase();
      let attrs = [];
      if (element.id) {
        attrs.push('id="' + element.id + '"');
      }
      if (element.classList.length > 0) {
        attrs.push('class="' + element.classList.value + '"');
      }
      const attrString = attrs.length > 0 ? ' ' + attrs.join(' ') : '';

      let content = '';
      for (const node of element.childNodes) {
        if (node.nodeType === 1) { // Element node
          content += getDomTreeAsString(node, depth + 1, maxDepth);
        } else if (node.nodeType === 3) { // Text node
          content += node.textContent;
        }
      }

      return '<' + tagName + attrString + '>' + content + '</' + tagName + '>';
    }

    const style = document.createElement('style');
    style.textContent =
      '.aistudio-focus-mode-highlight { box-shadow: inset 0 0 0 0.5px white, inset 0 0 0 1.5px #87a9ff !important; }' +
      '#aistudio-focus-mode-tag { position: absolute; display: none; background: #87a9ff; border-radius: 4px; border: 0.5px solid white; z-index: 10000; text-transform: lowercase; padding: 2px 4px; color: #32302c; font-family: Inter, sans-serif; font-size: 12px; font-style: normal; font-weight: 400; line-height: 16px; pointer-events: none; }';
    document.head.appendChild(style);

    let highlightedElement = null;
    let focusTag = null;
    let resizeObserver = null;
    let iframeLoaded = false;

    function positionFocusTag() {
      requestAnimationFrame(() => {
        if (!highlightedElement || !focusTag) return;
        focusTag.style.display = 'inline-flex';
        const rect = highlightedElement.getBoundingClientRect();
        focusTag.style.top =
          rect.top + window.scrollY - focusTag.offsetHeight - 5 + 'px';
        focusTag.style.left = rect.left + window.scrollX + 'px';
      });
    }

    if (window.ResizeObserver) {
      resizeObserver = new ResizeObserver(() => {
        positionFocusTag();
      });
    }

    function highlight(element) {
      if (!iframeLoaded) return; // Do not highlight if iframe is not loaded
      if (!focusTag) {
        focusTag = document.createElement('div');
        focusTag.id = 'aistudio-focus-mode-tag';
        document.body.appendChild(focusTag);
      }

      const hadHighlightedElement = !!highlightedElement;
      if (highlightedElement) {
        highlightedElement.classList.remove('aistudio-focus-mode-highlight');
        highlightedElement.removeAttribute('data-aistudio-tag-name');
        if (resizeObserver) {
          resizeObserver.unobserve(highlightedElement);
        }
      }
      focusTag.style.display = 'none';
      highlightedElement = element;
      const hasHighlightedElement = !!highlightedElement;

      if (!hadHighlightedElement && hasHighlightedElement) {
        window.addEventListener('resize', positionFocusTag);
        window.addEventListener('scroll', positionFocusTag, true);
      } else if (hadHighlightedElement && !hasHighlightedElement) {
        window.removeEventListener('resize', positionFocusTag);
        window.removeEventListener('scroll', positionFocusTag, true);
      }

      if (highlightedElement) {
        highlightedElement.setAttribute(
          'data-aistudio-tag-name',
          highlightedElement.tagName,
        );
        highlightedElement.classList.add('aistudio-focus-mode-highlight');
        focusTag.textContent = highlightedElement.tagName.toLowerCase();
        positionFocusTag();
        if (resizeObserver) {
          resizeObserver.observe(highlightedElement);
        }
      }
    }

    window.addEventListener('load', () => {
      iframeLoaded = true;
    });

    window.addEventListener('message', async (event) => {
      if (event.data?.type === 'highlight-element-at-point') {
        try {
          const element = document.elementFromPoint(
            event.data.x,
            event.data.y,
          );
          highlight(element);
        } catch (e) {
          highlight(null);
        }
      } else if (event.data?.type === 'highlight-element-by-selector') {
        try {
          const selector = event.data.selector;
          if (selector) {
            const element = document.querySelector(selector);
            highlight(element);
          } else {
            highlight(null);
          }
        } catch (e) {
          highlight(null);
        }
      } else if (event.data?.type === 'get-element-at-point') {
        try {
          const element = document.elementFromPoint(
            event.data.x,
            event.data.y,
          );
          const hostPort = (await bootstrapChannel).port;
          if (!element) {
            hostPort.postMessage({
              type: 'element-at-point-error',
              error: 'No element found at point',
              requestId: event.data.requestId,
            });
            return;
          }
          const selector = getElementSelector(element);

          let levelsUp = 0;
          let root = element;
          while(levelsUp < MAX_ANCESTOR_LEVEL && root.parentElement && root.parentElement.tagName.toLowerCase() !== 'html') {
            root = root.parentElement;
            levelsUp++;
          }
          const domString = getDomTreeAsString(root, 0, levelsUp + MAX_DESCENDANT_LEVEL);

          const styles = window.getComputedStyle(element);
          const css = {};
          for (let i = 0; i < styles.length; i++) {
            const key = styles[i];
            css[key] = styles.getPropertyValue(key);
          }
          hostPort.postMessage({
            type: 'element-at-point-result',
            element: {
              selector: selector,
              domString: domString,
              css: css,
              x: event.data.x,
              y: event.data.y,
            },
            requestId: event.data.requestId,
          });
        } catch (e) {
          const hostPort = (await bootstrapChannel).port;
          hostPort.postMessage({
            type: 'element-at-point-error',
            error: e.message,
            requestId: event.data.requestId,
          });
        }
      } else if (event.data?.type === 'change-element-style') {
        try {
          const selector = event.data.selector;
          if (selector) {
            const element = document.querySelector(selector);
            if (element) {
              element.style.setProperty(
                event.data.property,
                event.data.value,
                'important',
              );
              positionFocusTag();
            }
          }
        } catch (e) {}
      }
    });
  }

  window.addEventListener('keydown', async (event) => {
    if (event.key === 'Escape' && window.aistudio?.handleFullscreenEsc) {
      const hostPort = (await bootstrapChannel).port;
      hostPort.postMessage({type: 'exit-fullscreen'});
    }
  });
})();
// # sourceURL=iframe_shim.js
        </script>
        <base href="https://ai.studio">




    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KanthoLipi - AI Bengali Voice Generator</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Hind Siliguri', sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
        }
        .glass-effect {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.bottom-6{bottom:1.5rem}.right-8{right:2rem}.top-0{top:0px}.right-0{right:0px}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.mb-2{margin-bottom:0.5rem}.mb-5{margin-bottom:1.25rem}.mb-6{margin-bottom:1.5rem}.mb-8{margin-bottom:2rem}.mt-1{margin-top:0.25rem}.mt-12{margin-top:3rem}.mt-16{margin-top:4rem}.block{display:block}.flex{display:flex}.grid{display:grid}.h-1\.5{height:0.375rem}.h-24{height:6rem}.h-56{height:14rem}.h-full{height:100%}.h-6{height:1.5rem}.max-h-\[400px\]{max-height:400px}.min-h-screen{min-height:100vh}.w-1\.5{width:0.375rem}.w-24{width:6rem}.w-full{width:100%}.w-6{width:1.5rem}.max-w-7xl{max-width:80rem}.max-w-xs{max-width:20rem}.flex-1{flex:1 1 0%}.rotate-3{--tw-rotate:3deg;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.scale-105{--tw-scale-x:1.05;--tw-scale-y:1.05;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.transform{transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}@keyframes pulse{50%{opacity:.5}}.animate-pulse{animation:pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite}@keyframes spin{to{transform:rotate(360deg)}}.animate-spin{animation:spin 1s linear infinite}.cursor-not-allowed{cursor:not-allowed}.resize-none{resize:none}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-10{gap:2.5rem}.gap-2{gap:0.5rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-6{gap:1.5rem}.space-y-8 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(2rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(2rem * var(--tw-space-y-reverse))}.overflow-hidden{overflow:hidden}.overflow-y-auto{overflow-y:auto}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-\[2rem\]{border-radius:2rem}.rounded-\[3rem\]{border-radius:3rem}.rounded-full{border-radius:9999px}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-2{border-width:2px}.border-4{border-width:4px}.border-dashed{border-style:dashed}.border-blue-100{--tw-border-opacity:1;border-color:rgb(219 234 254 / var(--tw-border-opacity, 1))}.border-blue-600{--tw-border-opacity:1;border-color:rgb(37 99 235 / var(--tw-border-opacity, 1))}.border-slate-100{--tw-border-opacity:1;border-color:rgb(241 245 249 / var(--tw-border-opacity, 1))}.border-slate-50{--tw-border-opacity:1;border-color:rgb(248 250 252 / var(--tw-border-opacity, 1))}.border-white\/30{border-color:rgb(255 255 255 / 0.3)}.border-t-white{--tw-border-opacity:1;border-top-color:rgb(255 255 255 / var(--tw-border-opacity, 1))}.bg-\[\#0f172a\]{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-blue-50\/30{background-color:rgb(239 246 255 / 0.3)}.bg-blue-500{--tw-bg-opacity:1;background-color:rgb(59 130 246 / var(--tw-bg-opacity, 1))}.bg-blue-600{--tw-bg-opacity:1;background-color:rgb(37 99 235 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-50\/50{background-color:rgb(248 250 252 / 0.5)}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-slate-300{--tw-bg-opacity:1;background-color:rgb(203 213 225 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-blue-600{--tw-gradient-from:#2563eb var(--tw-gradient-from-position);--tw-gradient-to:rgb(37 99 235 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.to-indigo-700{--tw-gradient-to:#4338ca var(--tw-gradient-to-position)}.p-10{padding:2.5rem}.p-12{padding:3rem}.p-2\.5{padding:0.625rem}.p-5{padding:1.25rem}.p-8{padding:2rem}.p-2{padding:0.5rem}.p-4{padding:1rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.px-8{padding-left:2rem;padding-right:2rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-5{padding-top:1.25rem;padding-bottom:1.25rem}.py-7{padding-top:1.75rem;padding-bottom:1.75rem}.pb-12{padding-bottom:3rem}.pb-8{padding-bottom:2rem}.pr-4{padding-right:1rem}.text-center{text-align:center}.text-2xl{font-size:1.5rem;line-height:2rem}.text-4xl{font-size:2.25rem;line-height:2.5rem}.text-\[10px\]{font-size:10px}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-black{font-weight:900}.font-bold{font-weight:700}.font-medium{font-weight:500}.uppercase{text-transform:uppercase}.leading-none{line-height:1}.leading-\[2\]{line-height:2}.tracking-\[0\.2em\]{letter-spacing:0.2em}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.tracking-widest{letter-spacing:0.1em}.tracking-\[0\.3em\]{letter-spacing:0.3em}.text-blue-400{--tw-text-opacity:1;color:rgb(96 165 250 / var(--tw-text-opacity, 1))}.text-blue-500{--tw-text-opacity:1;color:rgb(59 130 246 / var(--tw-text-opacity, 1))}.text-blue-900{--tw-text-opacity:1;color:rgb(30 58 138 / var(--tw-text-opacity, 1))}.text-slate-300{--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.placeholder-slate-300::placeholder{--tw-placeholder-opacity:1;color:rgb(203 213 225 / var(--tw-placeholder-opacity, 1))}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_10px_20px_rgba\(0\2c 0\2c 0\2c 0\.1\)\]{--tw-shadow:0 10px 20px rgba(0,0,0,0.1);--tw-shadow-colored:0 10px 20px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_30px_60px_-15px_rgba\(0\2c 0\2c 0\2c 0\.05\)\]{--tw-shadow:0 30px 60px -15px rgba(0,0,0,0.05);--tw-shadow-colored:0 30px 60px -15px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-inner{--tw-shadow:inset 0 2px 4px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:inset 0 2px 4px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-blue-100{--tw-shadow-color:#dbeafe;--tw-shadow:var(--tw-shadow-colored)}.outline-none{outline:2px solid transparent;outline-offset:2px}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-700{transition-duration:700ms}.hover\:-translate-y-1:hover{--tw-translate-y:-0.25rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.hover\:border-slate-200:hover{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.hover\:bg-blue-50:hover{--tw-bg-opacity:1;background-color:rgb(239 246 255 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200:hover{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.hover\:shadow-blue-200:hover{--tw-shadow-color:#bfdbfe;--tw-shadow:var(--tw-shadow-colored)}.focus\:border-blue-500:focus{--tw-border-opacity:1;border-color:rgb(59 130 246 / var(--tw-border-opacity, 1))}.focus\:ring-4:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(4px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-blue-100:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(219 234 254 / var(--tw-ring-opacity, 1))}.active\:scale-95:active{--tw-scale-x:.95;--tw-scale-y:.95;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.disabled\:opacity-50:disabled{opacity:0.5}@keyframes bounce{0%, 100%{transform:translateY(-25%);animation-timing-function:cubic-bezier(0.8,0,1,1)}50%{transform:none;animation-timing-function:cubic-bezier(0,0,0.2,1)}}.group:hover .group-hover\:animate-bounce{animation:bounce 1s infinite}@media (min-width: 768px){.md\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}}@media (min-width: 1024px){.lg\:col-span-5{grid-column:span 5 / span 5}.lg\:col-span-7{grid-column:span 7 / span 7}.lg\:grid-cols-12{grid-template-columns:repeat(12, minmax(0, 1fr))}}</style><script src="https://cdn.jsdelivr.net/npm/html2canvas-pro"></script></head>
<body>
    <div id="root"><div class="min-h-screen pb-12 bg-slate-50"><nav class="bg-[#0f172a] text-white py-5 px-8 flex justify-between items-center shadow-xl sticky top-0 z-50"><div class="flex items-center gap-4"><div class="bg-blue-600 p-2.5 rounded-2xl rotate-3 shadow-lg">🎙️</div><div><h1 class="text-2xl font-black tracking-tight leading-none">KANTHOLIPI <span class="text-blue-500">PRO</span></h1><p class="text-[10px] font-bold text-slate-400 tracking-[0.2em] mt-1">ADVANCED BENGALI AI</p></div></div><button class="group relative flex items-center gap-2 bg-white text-slate-900 px-6 py-2.5 rounded-2xl font-black text-sm transition-all hover:bg-blue-50 active:scale-95 disabled:opacity-50 shadow-[0_10px_20px_rgba(0,0,0,0.1)]"><span class="text-lg group-hover:animate-bounce">📂</span>সব কোড ডাউনলোড</button></nav><div class="max-w-7xl mx-auto px-6 mt-12"><div class="grid grid-cols-1 lg:grid-cols-12 gap-10"><div class="lg:col-span-7"><div class="bg-white rounded-[3rem] p-10 shadow-[0_30px_60px_-15px_rgba(0,0,0,0.05)] border border-slate-100 h-full"><header class="mb-8"><h2 class="text-4xl font-black text-slate-900 mb-2">গল্পের সূত্রপাত করুন</h2><p class="text-slate-500 font-medium">আপনি সামান্য লিখলেই আমাদের AI সেটিকে একটি মহাকাব্যে রূপ দেবে।</p></header><div class="space-y-8"><div class="relative"><textarea class="w-full h-56 p-8 text-xl border-2 border-slate-50 rounded-[2rem] focus:ring-4 focus:ring-blue-100 focus:border-blue-500 transition-all outline-none resize-none bg-slate-50/50 text-slate-900 placeholder-slate-300 font-medium" placeholder="যেমন: একদিন বৃষ্টির বিকেলে হঠাৎ দেখা...">আসসালামু আলাইকুম সবাই কেমন আছেন</textarea><div class="absolute bottom-6 right-8 text-xs font-bold text-slate-300 bg-white px-3 py-1 rounded-full shadow-sm">31 অক্ষর</div></div><div><label class="text-lg font-black text-slate-900 mb-5 block flex items-center gap-2">কণ্ঠস্বর নির্বাচন <span class="w-1.5 h-1.5 bg-blue-500 rounded-full"></span></label><div class="grid grid-cols-2 md:grid-cols-4 gap-4"><button class="p-5 rounded-3xl border-2 transition-all flex flex-col items-center gap-3 border-slate-50 bg-slate-50/50 hover:border-slate-200 text-slate-900"><span class="text-4xl">👧</span><p class="font-bold text-xs uppercase tracking-wider">মেয়ে</p></button><button class="p-5 rounded-3xl border-2 transition-all flex flex-col items-center gap-3 border-blue-600 bg-blue-600 text-white shadow-xl shadow-blue-100 scale-105"><span class="text-4xl">👱</span><p class="font-bold text-xs uppercase tracking-wider">ছেলে</p></button><button class="p-5 rounded-3xl border-2 transition-all flex flex-col items-center gap-3 border-slate-50 bg-slate-50/50 hover:border-slate-200 text-slate-900"><span class="text-4xl">👶</span><p class="font-bold text-xs uppercase tracking-wider">বাচ্চা</p></button><button class="p-5 rounded-3xl border-2 transition-all flex flex-col items-center gap-3 border-slate-50 bg-slate-50/50 hover:border-slate-200 text-slate-900"><span class="text-4xl">👴</span><p class="font-bold text-xs uppercase tracking-wider">বয়স্ক</p></button></div></div><button class="w-full py-7 text-2xl font-black text-white rounded-[2rem] shadow-2xl transition-all transform active:scale-95 flex items-center justify-center gap-4 bg-slate-300 cursor-not-allowed" disabled=""><div class="w-6 h-6 border-4 border-white/30 border-t-white rounded-full animate-spin"></div>ম্যাজিক চলছে... (21.3s)</button></div></div></div><div class="lg:col-span-5 flex flex-col gap-6"><div class="bg-white p-10 rounded-[3rem] shadow-xl border border-slate-100 animate-in slide-in-from-right duration-700 overflow-hidden relative"><div class="absolute top-0 right-0 p-4"><button class="bg-slate-100 hover:bg-slate-200 p-2 rounded-xl transition-colors">📋</button></div><h3 class="text-[10px] font-black uppercase tracking-[0.3em] text-blue-500 mb-6">জেনারেটেড স্টোরি</h3><div class="text-slate-800 font-medium leading-[2] text-lg max-h-[400px] overflow-y-auto pr-4 scrollbar-hide">আপনার দেওয়া ছোট্ট কিন্তু অত্যন্ত অর্থবহ অভিবাদনটিকে কেন্দ্র করে একটি আবেগঘন ও জীবনমুখী অনুচ্ছেদ নিচে তুলে ধরা হলো:

**হৃদয়ের আঙিনায় এক চিলতে শান্তির সম্ভাষণ**

বিকেলের সোনাঝরা রোদ যখন জানলার পর্দা ভেদ করে পড়ার টেবিলের ওপর এসে লুটোপুটি খায়, তখন মনের গহীনে এক অদ্ভুত প্রশান্তি খেলা করে। যান্ত্রিক এই ব্যস্ত শহরের কোলাহলে আমরা সবাই যখন ক্লান্ত, ঠিক তখনই হৃদয়ের খুব কাছের কোনো মানুষের কণ্ঠস্বর যদি ভেসে আসে— **"আসসালামু আলাইকুম, সবাই কেমন আছেন?"**—তখন মনে হয় যেন তপ্ত মরুভূমিতে এক পশলা বৃষ্টির ছোঁয়া লেগেছে।

এই একটি মাত্র বাক্য, "আসসালামু আলাইকুম", কেবল একটি প্রথাগত অভিবাদন নয়; এটি একটি প্রার্থনা, একটি শুভকামনা। এর প্রতিটি অক্ষরের ভাঁজে লুকিয়ে আছে অপরিসীম শান্তি আর নিরাপত্তার প্রতিশ্রুতি। যখন আমরা কাউকে বলি "আপনার ওপর শান্তি বর্ষিত হোক", তখন অজান্তেই আমরা তার জন্য এক পরম মমতার চাদর বিছিয়ে দিই। আর তার পরপরই যখন প্রশ্ন আসে, "সবাই কেমন আছেন?", তখন সেই প্রশ্নের গভীরে লুকিয়ে থাকে এক নিবিড় আত্মিক টান।

আজকের এই কৃত্রিম পৃথিবীতে আমরা সবাই হয়তো ভালো থাকার অভিনয় করি, হাসিমুখে ছবি তুলি, কিন্তু মনের কোণে জমে থাকা ধুলিকণাগুলো কেউ ঝাড়তে আসে না। তাই যখন কেউ আন্তরিকভাবে জানতে চায় আমরা কেমন আছি, তখন থমকে দাঁড়াতে ইচ্ছে করে। মনে হয়, পৃথিবীর সব ব্যস্ততা তুচ্ছ করে এই মানুষটির সাথে কিছুক্ষণ গল্প করি। এই "কেমন আছেন" কথাটি কেবল শরীরের খবর নেয় না, এটি মনের খবর নেয়, আত্মার খবর নেয়। এটি আমাদের মনে করিয়ে দেয় যে, আমরা একা নই; আমাদের পাশে কেউ আছে, কেউ আমাদের মঙ্গলের কথা ভাবছে।

প্রিয় পাঠক, আপনাদের সবার প্রতি আমার এই একই প্রার্থনা—আপনারা যেখানেই থাকুন, যেভাবেই থাকুন, আপনাদের জীবন প্রশান্তিতে ভরে উঠুক। সময়ের স্রোতে ভেসে চলা এই ব্যস্ত জীবনে আমরা যেন একে অপরের প্রতি সহমর্মিতা আর ভালোবাসা বজায় রাখতে পারি। আপনাদের দিনটি কাটুক হাসিখুশিতে, আর রাতের প্রতিটি মুহূর্ত হোক শান্তিময়।

বলুন তো, আপনারা সত্যিই আজ কেমন আছেন? আপনাদের হৃদয়ের কোণে কি আজ কোনো আনন্দের সুর বাজছে, নাকি বিষণ্ণতার মেঘ জমেছে? মনে রাখবেন, মেঘের পরেই কিন্তু রোদের দেখা মেলে। তাই সবসময় ভালো থাকার চেষ্টা করুন এবং চারপাশের মানুষকেও ভালো রাখার চেষ্টা করুন। 

শান্তি আর ভালোবাসা ছড়িয়ে পড়ুক সবার মাঝে। শুভকামনা নিরন্তর।</div></div></div></div></div><footer class="mt-16 text-center pb-8"><p class="text-slate-400 text-xs font-bold uppercase tracking-widest">Powered by Gemini 3 Flash &amp; KanthoLipi Core</p></footer></div></div>



        <script type="module" onerror="console.warn('Failed to load the app. Try reloading it.')">import '@/index';</script>
        </body></html>
