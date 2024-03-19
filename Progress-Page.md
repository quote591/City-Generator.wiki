This page is to have a date and a current image of what has been done. This is for logging terms

## 13/10/23
![Screenshot from 2023-10-13 00-48-10](https://github.com/Quote121/City-Generator/assets/51723488/3225da56-6099-4dc4-9a3d-a30ce375eabd)

Added 2D sprites that face you at all times (billboards)

## 18/10/23
![Screenshot from 2023-10-18 22-41-40](https://github.com/Quote121/City-Generator/assets/51723488/8a9445d9-28d5-4538-9caf-9754da8b4ac3)

Added bounding boxes to imported 3D assets

## 24/10/23
![image](https://github.com/Quote121/City-Generator/assets/51723488/8a80da69-1357-40f9-9a68-0f5fb75b25e1)

Screenshot of the current terrain with trees and a few buildings. Non procedural generation. Tree placement is random

## 25/10/23
![image](https://github.com/Quote121/City-Generator/assets/51723488/30301eda-7b75-4caa-a3ba-a3084437aad3)

Skybox has been added which makes the scene look a lot better.

![image](https://github.com/Quote121/City-Generator/assets/51723488/e1333654-9fff-40ff-bf8e-faec8640da89)

Using perlin noise generator and 3 different building models this is what can be created. There are about 2200 building and 100 trees. Frame rate is stuttering a bit. This isn't a concern as density is very high and we can make a realistic scene with this amount of assets.

## 27/10/23
Caching implemented. Running against v1.0_mvp and current commit (f5de6cfa43c23536d4b4e660aef342167c434714)

![image](https://github.com/Quote121/City-Generator/assets/51723488/aae5bc1c-de60-47eb-83ce-73528a2ffb38)
![image](https://github.com/Quote121/City-Generator/assets/51723488/3eb6eb6a-d040-472d-873c-1b6147cbcdf8)

The performance is drastic. A 10+ fold increase in this scenario. With about 150 assets.
In this scenario we have around 2500+ assets. 

![image](https://github.com/Quote121/City-Generator/assets/51723488/61e1a8bb-d063-41cc-ae5c-71d578264a75)
![image](https://github.com/Quote121/City-Generator/assets/51723488/650d2311-8308-49a0-a8ee-7afff398076d)

First at around 35fps. Second (with cache) sits at 60 fps.
The benefits are grand. Quick load time, higher frame rate and lower memory usage. 

## 19/11/23
Point lights added. ImGui over-hall

![image](https://github.com/Quote121/City-Generator/assets/51723488/b1372c66-06be-4f21-94db-a806d4a45685)
![image](https://github.com/Quote121/City-Generator/assets/51723488/a5c8053a-0a80-44c6-9168-22027c58e5bb)
![Screenshot from 2023-11-23 13-06-08](https://github.com/Quote121/City-Generator/assets/51723488/66782271-b4ad-4154-bb77-bf771e48fdb3)

## 11/12/23
First look at the road generation (WIP)
![image](https://github.com/Quote121/City-Generator/assets/51723488/4e3a5136-d00f-4ed2-b336-07a53397cf75)

This image demo straights the ability to divide the road in to a set number of polygons and that you can give it arbitrary positions and 
height.
The smaller lines indicate where vertexes will be on the mesh strip.

## 12/12/23
Road mesh has been implemented
![image](https://github.com/Quote121/City-Generator/assets/51723488/cb327469-6b11-4c75-99c3-3103c2342da0)

later versions will hopefully round the edge off so that we can connect them together

## 14/12/23
Rounded edges first version
![Screenshot from 2023-12-14 01-08-15](https://github.com/Quote121/City-Generator/assets/51723488/733ba42e-6a84-4510-992c-28a0c0679dff)

## 30/12/23
Road finished, without shading and textures
![image](https://github.com/Quote121/City-Generator/assets/51723488/78712ff7-b515-4795-878f-20c129952ae5)

## 03/01/24
Road now has lighting
![image](https://github.com/Quote121/City-Generator/assets/51723488/4802c2fa-a445-4f9e-822c-7ff0f3c59198)

Lighting bugs fixed Roads now look good under lighting
![image](https://github.com/Quote121/City-Generator/assets/51723488/498d2baf-b4bd-43cc-9d27-f48e31c38607)

## 31/01/24
Road generation with L-systems
![image](https://github.com/Quote121/City-Generator/assets/51723488/3ba95dd2-8c1e-4919-b124-d34928f402b5)

Using a grammar I can generate any set of roads, all end nodes are tracked, angles and length can be changed which will allow for realistic looking generation

![image](https://github.com/Quote121/City-Generator/assets/51723488/59d134a1-6eca-4c1f-8afc-b6f5bba46dbe)

Easy to add new grammar rules

## 9/02/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/03e79694-042e-4106-9bd3-f5d83722678b)

Road end node generation has been improved to deal with floating point arithmetic errors. This is a iteration 4, red roads indicate generated from end nodes

## 12/02/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/674c6c61-e06b-451c-9f52-32a6c27423cb)

After learning RenderDoc debugging is now a lot faster and have started the creation of zones, here is a visual of where those areas are. Splitting those areas into cells and determining where areas are free for buildings to go will be the next section.

## 14/02/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/2ea1c2b7-7392-42ce-9033-514969d1178e)

Now I can determine which zones are being crossed by a road and remove them from the pool of zones that can be considered for an asset to be put in.
Red zones indicate that they are being overlapped by a road. This uses the SAT (Separating Axis Theorem) to determine collision.

## 2/03/24
![Screenshot from 2024-03-02 20-20-11](https://github.com/Quote121/City-Generator/assets/51723488/6e1cbecd-4696-4cbd-a1ca-127585aaee26)

First buildings generated adjacent to the roads

## 4/03/24
![Screenshot from 2024-03-04 13-22-56](https://github.com/Quote121/City-Generator/assets/51723488/60e47932-f070-4a34-9ae5-1b49ca2e9483)

Building placement errors fixed, buildings are now instance rendered.

## 6/03/24
![Screenshot from 2024-03-06 15-48-08](https://github.com/Quote121/City-Generator/assets/51723488/e2fd7959-bbd9-4fd0-8f45-e763fd8b459a)
![image](https://github.com/Quote121/City-Generator/assets/51723488/766ece0c-09bb-47f3-8870-df388bfd06ba)
![image](https://github.com/Quote121/City-Generator/assets/51723488/0efc334f-619c-4dd9-a15e-ed0abe4ade2d)


New assets and collision detection to remove overlapping buildings.
A few lights added too to see what a night scene could look like

## 9/03/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/bbb145a7-c28d-46a3-b09d-036dd7859dd4)

Randomness is being tested, can repeat the generated roads with the given seed.

![image](https://github.com/Quote121/City-Generator/assets/51723488/4415f799-8099-4adf-bcd3-98a13b5d03db)

First generation with randomness and highways linking the cities together.

## 11/03/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/73d46ae1-5035-4c9b-a62c-2ed95f615e79)

Can test if a ray from the cursor goes through a OBB. This is the basis to our selection algorithm

## 14/03/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/9b6dc7c3-f289-423e-9ceb-6ed8b780cf79)
![image](https://github.com/Quote121/City-Generator/assets/51723488/77a3db86-0d74-4f36-a094-318817e783ef)


Instance renderer optimisations, getting 100+ FPS with 15000 assets and 8000 roads.

## 15/03/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/8796aee3-ad9e-414a-93c6-18ff94941863)

Runtime selection puts bounding boxes around whatever it hits.

![image](https://github.com/Quote121/City-Generator/assets/51723488/3a183210-a5e2-41ec-8cd5-a275827b6e9a)

Skybox selection menu

## 19/03/24
![image](https://github.com/Quote121/City-Generator/assets/51723488/6a33e560-0619-4dfc-80e6-49ad2b6d5ba8)

Building heights based on density

![image](https://github.com/Quote121/City-Generator/assets/51723488/54d3557e-0c9d-49af-90cf-7e765c2c21d4)

Skyboxes have corresponding lightings now too

![image](https://github.com/Quote121/City-Generator/assets/51723488/388a2df2-4edc-424d-a649-d7121aa82a39)

Added sprites to the highways