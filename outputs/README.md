# Outputs

This folder is generated automatically when you run the notebook.

## Structure created after running

```
outputs/
├── models/          ← saved model weights (.pth files)
├── visualizations/  ← all plots (PNG files)
├── results/         ← CSV result tables
└── centralised/     ← centralised baseline model weights
```

These files are excluded from version control via `.gitignore`
because model weights can be hundreds of MB.

To reproduce all outputs, run the notebook from Cell 1 to Cell 31.
