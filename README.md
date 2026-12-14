# VR Lab Panorama

360° tour of the university chemistry lab with two device trainings: centrifuge (Nüve NF 1200R) and drying oven (VWR DRY-Line).

Full project document with screenshots: [Docs/PRD.pdf](Docs/PRD.pdf)
Side project of VRLabDigitalTwin: the 3DGS model was too blurry away from the photo spots, so this version shows one 360° image per spot.

**Team:** Taha Zeeshan, Isra Sytari, Zeliha Ilgın Güven (Group 7)

## How it works
- Start menu: "Laboratuvarı Gez" (free tour), "Santrifüj Eğitimi", "Etüv Eğitimi". An "Ana Menü" button on the left wrist brings you back.
- In the free tour, info markers explain the objects at each spot; device cards have an "Eğitime Başla" button.
- Training screen: step x / 7, progress bar, error counter (3 errors = failed), safety checklist, result screen.
- 4 spots: Giriş, Cihaz Alanı, Kimyasal Dolap, Santrifüj Tezgahı. Blue buttons jump between them.
- Panoramas were generated with ChatGPT from our real lab photos (4 photos per spot), then the seams were fixed and the images scaled to 4096x2048. They are AI images based on real photos, not real 360° photos.
- The buttons point in the real directions, measured from the camera positions of the 3DGS reconstruction.
- At the Cihaz Alanı spot: a second training for the VWR DRY-Line drying oven (7 steps, 105 °C drying).
- Sounds (self-made, no copyright) for right/wrong steps, result and device run; controller vibration on each step.
- A part dropped outside its socket counts as an error (PRD test table).
- At the centrifuge spot: info panel with a real photo, safety checklist, 7 training steps, tube into rotor, power/start buttons on the real device, speed choice, result screen.

## Try it without a headset
Open `Assets/Scenes/PanoramaTour.unity`, Game view on **Game**, press Play, click into the Game view.
- Look: hold right mouse + drag. Left controller: `B`, right controller: `N` (or `[` / `]`).
- All buttons, also Güç and Başlat on the device: trigger `T`. Only the tube is grabbed with grip `G`.

## Tech
Unity 6000.3.28f1, URP, OpenXR, XR Interaction Toolkit 3.3.2. Training scripts are shared with VRLabDigitalTwin (`Assets/_Project/Scripts`).
