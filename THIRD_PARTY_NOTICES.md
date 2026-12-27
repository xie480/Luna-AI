# License scope and third-party notices

The root [LICENSE](LICENSE) (MIT) covers only the original source code and documentation for which Yilena holds the necessary rights. It does not license third-party works, dependencies, trademarks, or other material merely because they appear in this repository. Any independently licensed portions retain their own copyright notices and license terms.

## Excluded material and separate permissions

- `asset/`: interface preview images; the images, artwork, characters, model representations and third-party material depicted in them are not offered under MIT. The necessary redistribution rights for third-party visual material have not been independently established.
- Live2D/Cubism runtime, character models, model textures, expression/motion files, fonts, voice assets, and external AI models: the integration code is covered only to the extent originally authored; the referenced or locally supplied materials remain under the respective providers' or rights holders' terms. A reference to a model does not grant rights to its files.
- `node_modules/`, `.vite/`, `backend/ai-service/scripts/build/` and `backend/ai-service/scripts/dist/`: generated caches, packaged binaries and bundled runtime dependencies are outside this MIT grant. In particular, the PyInstaller-built executables and their bundled Python libraries have not been audited for redistribution. Build from source with legitimately obtained dependencies and preserve all applicable upstream notices before distributing binaries.
- `frontend/src/renderer/components/LoadingScreen/eventHorizonShader.glsl`: shader source includes noise/hash routines whose provenance has not been independently established, so this file is excluded from the MIT grant pending verification.
- Third-party libraries installed through `frontend/package.json`, `frontend/package-lock.json`, or Python dependency declarations (including Electron, React, PixiJS, pixi-live2d-display, FastAPI, LangGraph, and other runtime components) are governed by their upstream licenses. The package and lock files identify dependencies; they do not sublicense them.
- External services and assets not included in this repository may be separately subject to provider terms, trademark restrictions, and commercial-use requirements.

No additional rights are granted to material of unverified origin. Retain existing third-party notices and independently verify distribution permissions before bundling third-party artifacts.
