# Approaches
Right now there is two approaches to do it:

* Create 2 swapchains with array size of 1
* Create 1 swapchain with array size 2 and use Texture2dArray

## Create 2 swapchains with array size of 1
![](https://i.imgur.com/JKIkjFO.png)
This method was used in HelloXR example, and Monado's simple example. Basicly, you just create 2 swapchains, and use each swapchain for each eye.
This approach has some downsides, and I cannot recommend it for anyone, but it works.

To display such image, you should edit subimages at frame stream end
```rust
let left_subimage: xr::SwapchainSubImage<xr::OpenGL> = openxr::SwapchainSubImage::new()
    .swapchain(swap_chain_left)
    .image_rect(eye_rect);
let right_subimage: xr::SwapchainSubImage<xr::OpenGL> = openxr::SwapchainSubImage::new()
    .swapchain(swap_chain_right)
    .image_rect(eye_rect);
```

## Create 1 swapchain with array size 2 and use Texture2dArray
![](https://i.imgur.com/PVNdo2c.png)
This method is much better, but it haven't been used at the moment this article was written. First, we create a single swapchain like this:
```rust
let swapchain_create_info: xr::SwapchainCreateInfo<xr::OpenGL> = xr::SwapchainCreateInfo{
    create_flags: xr::SwapchainCreateFlags::EMPTY,
    usage_flags: xr::SwapchainUsageFlags::COLOR_ATTACHMENT | xr::SwapchainUsageFlags::SAMPLED,
    format: GL_RGBA8,
    sample_count: 1,
    width: self.resolution.0,
    height: self.resolution.1,
    face_count: 1,
    array_size: 2,
    mip_count: 1
};
```

The only difference here is array size. As we are doing stereo rendering, I set it to 2. Now, we want to render into it. But, you cannot just take 2 different images using acquire_image, instead you get single texture array. To work with it, let's change our old Texture2d to Texture2dArray. Like this
```rust
let texture_array = unsafe{
    glium::texture::texture2d_array::Texture2dArray::from_id(
        &self.context,
        glium::texture::UncompressedFloatFormat::U8U8U8U8,
        swapchain_image,
        false,
        glium::texture::MipmapsOption::NoMipmap,
        glium::texture::Dimensions::Texture2dArray{
            width: self.xr.resolution.0,
            height: self.xr.resolution.1,
            array_size: 2,
        }
    )
};
```
Keep in mind, you have to set array_size to 2! Now, you can simple grab texture you need
```rust
let texture_left = texture_array.layer(0).unwrap().mipmap(0).unwrap();
let texture_right = texture_array.layer(1).unwrap().mipmap(0).unwrap();
```

To display correct image, you should pass correct array index into eye's subimage. Like this
```rust
let left_subimage: xr::SwapchainSubImage<xr::OpenGL> = openxr::SwapchainSubImage::new()
    .swapchain(swap_chain)
    .image_array_index(0)
    .image_rect(eye_rect);
let right_subimage: xr::SwapchainSubImage<xr::OpenGL> = openxr::SwapchainSubImage::new()
    .swapchain(swap_chain)
    .image_array_index(1)
    .image_rect(eye_rect);
```