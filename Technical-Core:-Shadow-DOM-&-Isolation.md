 # Why Shadow DOM? > Because Shopify and others struggle with CSS bleeding. In Omnora Labs, the merchant's design is Surgically Isolated.

The SafeRenderer ensures that whatever custom CSS or blocks are injected, the Core Dashboard remains untouched. This is how we achieve "Hyper-Modularity" without the system collapsing.

If you are working on the Renderer.tsx, remember: Isolation is Security.