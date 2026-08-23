<img width="1920" height="1080" alt="Metallic_BSDF+_Showcase(4)" src="https://github.com/user-attachments/assets/be90d1fe-dbfd-41af-b480-b96d7c9ba6e2" />

# Metallic BSDF Plus - Overview

Metallic BSDF+ is a complete rework of the Blender Metallic BSDF node that includes many additional parameters and improvements. These include:

- Multi-layer roughness for extremely realistic material roughness and reflections

- Fresnel roughness adjustments for enhanced reflections at high glancing angles for even more realism

- Physically accurate material presets for every common metal and many common alloys

- Metal anodization with voltage inputs for perfect material colorization

- Brushed metal surface parameters to replicate brushed metal surfaces with unparalleled fidelity

- Scratches and wear for extra detail and options

...And much much more.

The results of these additions and reworks are better, more physically accurate, and more customizable metallic materials that are easier and faster to create and adjust. And as always, zero AI was used in the creation of this project. 

Currently there are 30 material presets encompassing most common metals and some alloys, with more on the way. Each parameter of the node has detailed explanations upon cursor hover defining what the parameter does, and how it does it. All physically based materials use technical data taken directly from research papers and material studies. All sources are cited to make it easier to verify the accuracy of the provided Material Presets, and to make it easier to explore the data and/or create your own material presets. Sources cited can be found in the documentation page. 

<img width="1920" height="1080" alt="30_Materials(1)" src="https://github.com/user-attachments/assets/255f1937-ae0b-4fe3-8199-5218a5c3c7ad" />
# Effects

The Metallic BSDF+ node contains Multiple material effects, as shown below.
Brushed metal





Sparse Scratches


Dense Scratches


Annodization


Discoloration


# Render Speed Comparisons

Render tests were conducted using a simple scene containing one UV sphere and a single HDRI. The scene was rendered using 4096 samples with Optix denoising using an Nvidia RTX 5060ti GPU. The scene was rendered three times using the base Metallic BSDF, and then three times using the custom Metallic BSDF+ node.

The built in Metallic BSDF node had render times of 18.19, 18.24, and 18.35 seconds respectively for each render. 

The Metallic BSDF+ Node with all effects enabled had render times of 26.21, 26.22, and 26.09 seconds respectively for each render.
