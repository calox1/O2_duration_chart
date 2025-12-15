# 🫁 Medical Oxygen Cylinder Duration Calculator

A mobile-friendly, web-based calculator for estimating medical oxygen cylinder duration based on cylinder size, pressure, flow rate, and delivery device type.

## Features

- **All standard cylinder sizes**: M6 (B), M9 (C), D, E, G, and H/K
- **Real-time calculations** with customizable parameters
- **Conserving device support**:
  - Continuous flow (no device) - 1:1 ratio
  - Passive conserving device - 2:1 ratio
  - Electronic conserving device - 5:1 ratio
- **Printable reference charts** for field use
- **Mobile-optimized** responsive design
- **Works offline** once loaded

## Live Demo

Visit the calculator: [Your GitHub Pages URL]

## How to Use

### Interactive Calculator
1. Select your cylinder size (M6, M9, D, E, G, or H/K)
2. Enter the current cylinder pressure in PSI
3. Enter the flow rate in liters per minute
4. Select the delivery device type
5. Click "Calculate" to see estimated duration

### Print Reference Charts
- Click the "Print Chart" button to generate printable reference tables
- Charts include all delivery device types
- Perfect for field staff and patient education

## Formula

```
Duration (minutes) ≈ ((PSI − 200) × Tank Factor) ÷ Flow Rate × Device Multiplier
```

- **PSI**: Current cylinder pressure
- **200 PSI reserve**: Safety margin for most regulators
- **Tank Factor**: Varies by cylinder size (see reference table)
- **Device Multiplier**: 1 (continuous), 2 (passive), or 5 (electronic)

## Tank Factors

| Cylinder | Common Name | Factor |
|----------|-------------|--------|
| M6       | B           | 0.22   |
| M9       | C / MC      | 0.31   |
| D        | –           | 0.16   |
| E        | –           | 0.28   |
| G        | –           | 2.41   |
| H / K    | –           | 3.14   |

## Conserving Devices

| Device Type  | Ratio | Duration Multiplier | Notes                           |
|--------------|-------|---------------------|----------------------------------|
| Continuous   | 1:1   | 1×                  | Standard continuous flow        |
| Passive      | 2:1   | 2×                  | Pneumatic, inhalation-triggered |
| Electronic   | 5:1   | 5×                  | Pulse-dose delivery             |

**Note**: Device settings are NOT equivalent to continuous flow. A 2 L/min setting on a passive device ≈ 1 L/min continuous flow.

## Deployment

### GitHub Pages
1. Fork or clone this repository
2. Go to repository Settings → Pages
3. Select "Deploy from main branch"
4. Your calculator will be live at: `https://[username].github.io/[repo-name]/`

### Self-Hosting
Simply upload `index.html` to any web server. No dependencies required.

### Offline Use
Download `index.html` and open it in any modern web browser. Works completely offline.

## Browser Compatibility

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Android)

## Disclaimer

**FOR REFERENCE ONLY**: This calculator provides estimates based on standard formulas. Actual duration may vary based on:
- Patient breathing patterns
- Altitude and temperature
- Equipment efficiency and condition
- Regulator design and settings

Always follow manufacturer guidelines and clinical protocols. Consult appropriate medical professionals for patient-specific recommendations.

## License

MIT License - feel free to use, modify, and distribute.

## Contributing

Contributions welcome! Please feel free to submit pull requests or open issues for:
- Bug fixes
- New features
- Documentation improvements
- Additional cylinder sizes or device types

## Credits

Created for CalOx Health Services and medical equipment professionals.

---

**Note**: Values are estimates only. Always maintain appropriate safety margins and follow regulatory requirements for medical oxygen delivery.
