# Cranbrook
HIU selection tool
# Cranbrook Heating Impact Analysis Tool

![Heating Analysis](https://img.shields.io/badge/Heating-System%20Analysis-blue)
![CIBSE Compliant](https://img.shields.io/badge/CIBSE-CP1%20Compliant-green)
![Building Regs](https://img.shields.io/badge/Building%20Regs-L1A%20Compliant-orange)

A professional tool for analysing heating system performance when retrofitting Heat Interface Units (HIUs) into existing properties. Identifies design failures and compliance issues with UK building standards.

## 🚀 Quick Start

1. **Open the tool**: Open `index.html` in any modern browser
2. **Configure your system**: Enter flow/return temperatures and system parameters
3. **Analyze results**: See immediate performance impact and compliance status
4. **Generate reports**: Export detailed analysis for disputes or documentation

## 📊 What This Tool Solves

### The Problem
Many HIU retrofits fail because:
- Radiators sized for 75/55°C systems can't handle low-temperature operation
- Undersized pumps cause hydraulic collapse
- Systems can't maintain legal minimum temperatures (18°C)

### Real-World Impact
- **60/40°C systems** provide only 65% of design heat output
- **10mm pipework** consumes 33-52% of pump capacity per circuit
- **Struggle points** as high as +5°C (fails on cool autumn days)

## 🛠️ Key Features

### Instant Performance Analysis
- **Radiator output** at target temperatures vs design
- **Flow requirements** and hydraulic calculations
- **Maximum achievable temperatures** at design conditions
- **Struggle points** - when system begins to fail
- **Warm-up times** from cold start

### Compliance Checking
- **CIBSE CP1:2020** - Heat Networks Code of Practice
- **BS EN 12831-1:2017** - Heat load calculations
- **BS 6700:2006** - Hydraulic design
- **Building Regulations** Part L1A - Energy efficiency

### Professional Outputs
- **Visual charts** showing performance degradation
- **Standards compliance** assessment
- **Exportable reports** for disputes
- **Configuration saving** for multiple properties

## 📋 How to Use

### Basic Configuration
1. **Design Conditions**: Set your original system parameters (typically 75/50°C)
2. **Target Conditions**: Enter proposed HIU temperatures (e.g., 60/40°C)
3. **System Parameters**: Input heat load, available pump head, pipework details

### Advanced Options
- Pipe material/size selection (Hep2O vs Polypipe resistance)
- Radiator performance exponent (typically 1.3)
- Hydraulic calculations with equivalent lengths
- Building thermal mass for warm-up times

### Interpreting Results

| Metric | Good | Warning | Critical |
|--------|------|---------|----------|
| Radiator Output | >80% | 65-79% | <65% |
| Pump Head | Adequate | Marginal | Insufficient |
| Max Temperature | ≥Setpoint | 18-20°C | <18°C |
| Struggle Point | ≤0°C | +1 to +4°C | ≥+5°C |

## 🏗️ Technical Foundation

### Calculations Based On
```javascript
// Radiator Output
output = design_output * ((T_mean - 21) / ΔT_design)^1.3

// Flow Requirements  
flow_Ls = heat_load_kW / (4.186 * ΔT)

// Hydraulic Head
head_required = system_resistance / 9807
```

### Standards Implemented
- **CIBSE/ADE CP1:2020** - Primary design standard
- **BS EN 12831-1:2017** - Heat loss methodology
- **BS 6700:2006** - Hydraulic design requirements
- **BS 7593:2019** - Water treatment impacts

## 📁 Project Structure

```
heating-tool/
├── index.html              # Main application
├── README.md              # This file
├── docs/                  # Technical documentation
│   ├── standards.md       # Detailed standards reference
│   └── calculations.md    # Technical methodology
└── examples/
    └── sample-report.json # Example output
```

## 🎯 Use Cases

### For Professionals
- **Design Validation**: Check HIU system proposals before installation
- **Dispute Evidence**: Generate standards-compliant failure analysis
- **Remediation Planning**: Quantify required upgrades
- **Expert Witness**: Court-admissible technical analysis

### For Residents
- **Understand System Limitations**: Why your heating doesn't work
- **Evidence for Complaints**: Professional-grade analysis
- **Negotiation Tool**: Quantify required fixes

## 🔧 Technical Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server requirements - runs entirely client-side
- JavaScript enabled
- Local storage for saving configurations (optional)

## 📚 Real-World Validation

This tool is based on actual failure analysis from the Cranbrook development, where:
- 60/40°C HIU systems provided only 65% of required heat
- 4m pump heads were specified vs 6m required
- Systems failed to maintain 18°C in winter conditions

## 🤝 Contributing

We welcome contributions from:
- Heating engineers and designers
- Building services professionals
- Legal professionals dealing with construction disputes
- Residents with technical backgrounds

### Areas for Improvement
- Additional radiator types and exponents
- More detailed pipework resistance databases
- Enhanced maintenance degradation modeling
- Integration with SAP calculations

## ⚖️ Legal Notice

This tool provides technical analysis based on UK building standards. While every effort has been made to ensure accuracy, users should:
- Verify calculations for critical applications
- Consult qualified professionals for legal disputes
- Understand that this is an analysis tool, not a design tool

## 📄 License

MIT License - free for professional and personal use

## 🆘 Support

For technical issues or questions:
1. Check the calculations documentation in `/docs`
2. Review the embedded standards references in the tool
3. Create an issue with specific system parameters and unexpected results

---

**Built with ❄️ for those tired of cold homes**
