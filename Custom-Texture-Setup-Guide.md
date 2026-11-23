This guide will go over how to setup textures for importing a custom model into RE ENGINE. These instructions will assume that you have a basic understanding of the engine's texture types. If not, please visit this [page](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/Textures#texture-types). This will also apply for other RE ENGINE games if they follow a similar channel layout.

You will need to own Photoshop to organize the Red, Green, Blue and Alpha channels correctly. If you don't, then you need to obtain it or find an online equivalent.

Texture types that will be covered:

- ALBM/ALBD
- NRMR
- ATOS/ATOC/ACOT/ATOD

> [!IMPORTANT]
> The PBR breakdown of these texture types can be found [here](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/Custom-Model-Importing-Guide#pbr-materials-introduction).

# ALBM/ALBD:

All three **Red**, **Green** and **Blue** channels should contain only the color. For the **Alpha** channel, put your metal map here if your custom model includes one. If you're making an ALBD texture, you will need to invert the metal map. If your texture(s) have no **Alpha** channel then you will need to add one.

To add an **Alpha** channel, click the plus button on the very bottom of the Channels tab (the third one):

<img width="156" height="36" alt="Photoshop_uISsTNYDsI" src="https://github.com/user-attachments/assets/45ca169e-a6f2-478b-aea7-ace1942a1ec2" />

To invert a channel: **Select the channel > Image > Adjustments > Invert**

<img width="451" height="535" alt="Photoshop_840tD2lcyL" src="https://github.com/user-attachments/assets/3be2de8d-5f32-4815-bcd1-4d5e973c114e" />


ALBM w/ metal map:

<img width="295" height="236" alt="Photoshop_KpWSQjKxcO" src="https://github.com/user-attachments/assets/c22cc9a1-58be-4c2e-a675-e1291b659d4c" />

ALBD w/ metal map (inverted):

<img width="296" height="235" alt="Photoshop_bgKY8uTD3G" src="https://github.com/user-attachments/assets/e343efe8-2e05-41ae-8f5e-ca1e82f25996" />


If you don't have a metal map, this is what the **Alpha** channel should look like for both -

ALBM:

<img width="295" height="244" alt="Photoshop_FI6ObXPvdW" src="https://github.com/user-attachments/assets/de21cbd7-ed48-40ef-828b-b8c113d50802" />


ALBD:

<img width="298" height="247" alt="Photoshop_wDBVVwIZn4" src="https://github.com/user-attachments/assets/e2f0efd0-bf51-4f5a-b44d-9da6106662ab" />

> [!NOTE]
Your ALBM texture may look "invisible" outside of Photoshop.

# NRMR:

Most Normal maps will already be setup with the **Red** and **Green** channels in use, the only difference is the **Blue** channel is unused and Roughness goes inside the **Alpha** channel.

If the **Blue** channel already appears white then you can leave it.

<img width="297" height="241" alt="Photoshop_LVzcntcu9L" src="https://github.com/user-attachments/assets/aca59783-8268-407c-b564-692674f1a1cb" />


# ATOS/ATOC/ACOT/ATOD:

If your custom model includes an Ambient Occlusion map, put it in the **Blue** channel. For transparency, put the Alpha Transparency map in the **Red** channel. You will need to enable **BaseAlphaTestEnable** material flag in your MDF to enable transparency and make sure the material you're using supports it. All remaining unused channels should be left completely white.

ATOS/ATOC/ACOT/ATOD (Ambient Occlusion):

<img width="297" height="244" alt="Photoshop_ssijsrjYOV" src="https://github.com/user-attachments/assets/e1729d71-7cd8-4cbb-bdbf-bab793e18a2e" />


ATOS/ATOC/ACOT/ATOD (Alpha Transparency):

<img width="299" height="252" alt="Photoshop_N03zQ8lHB8" src="https://github.com/user-attachments/assets/06312a33-4ad5-43b3-afef-743838156726" />
