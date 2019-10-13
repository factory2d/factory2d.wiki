public template<typename T> static T * **Load(std::string path)**;

## Description
Use to load different types of assets.

``` C++
// Picture
F2D::Picture *p = new F2D::Picture();
p = F2D::AssetManager::Load<F2D::Picture>("Assets/picture.png");
```