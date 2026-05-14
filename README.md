# nc2costexplorer

# Nutanix NC2 Global Instance Explorer (2026 Edition)

An interactive, data-driven visualization tool for exploring **Nutanix Cloud Clusters (NC2)** across AWS, Azure, and Google Cloud Platform. This tool provides architects with real-time hardware specifications, heterogeneous cluster logic, and multi-year TCO projections.

## 🚀 Features

* **Interactive Global Map**: Select regions across AWS, Azure, and GCP to see local instance availability.
* **Deep Spec Visualization**: Granular details for every supported bare-metal node:
    * Intel/AMD/Graviton CPU Core counts.
    * Memory (RAM) capacity.
    * Local NVMe / SSD disk layouts.
* **AWS Heterogeneous Logic**: Built-in compatibility engine to identify valid mixed-node configurations (Group A vs. Group B).
* **Financial Modeler**: 
    * **On-Demand** vs. **1YR/3YR Savings Plans**.
    * NCI Software + Cloud Infrastructure combined TCO.
* **Multi-Cloud Comparison**: Side-by-side analysis of performance-to-price ratios across providers.

## 🛠️ Tech Stack

- **Framework**: React 19+
- **Styling**: Tailwind CSS
- **Maps**: React-Simple-Maps / TopoJSON
- **Icons**: Lucide-React
- **Deployment**: Optimized for Vercel / GitHub Pages

## 📦 Installation & Local Development

1. **Clone the repository**
   ```bash
   git clone [https://github.com/issaquahd/nc2-explorer.git](https://github.com/issaquahd/nc2-explorer.git)
   cd nc2-explorer
