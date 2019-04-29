You cannot just simple use glutin at current state, as you cannot get all the components you need to construct OpenXR session. There is an list of all the components we need(From OpenXRs docs):

* x_display: *mut Display
* visualid: u32
* glx_fb_config: GLXFBConfig
* glx_drawable: GLXDrawable
* glx_context: GLXContext

As we cannot get all those components using glutin, we have to do custom backend using xlib and glx. To construct all the components listed on top, you can use following code:

```rust
let mut fbcount = 0;
let visual_attribs = [0];

let context_attribs = [
    glx::GLX_RGBA, glx::GLX_DEPTH_SIZE, 24, glx::GLX_DOUBLEBUFFER, 0
];
unsafe{
    let display = xlib::XOpenDisplay(ptr::null());
    let root = xlib::XDefaultRootWindow(display);
    let visual = glx::glXChooseVisual(display, 0, context_attribs.as_ptr() as *mut _);
    let context = glx::glXCreateContext(display, visual, 0 as glx::GLXContext, true as xlib::Bool);
    let fb_config = glx::glXChooseFBConfig(display, xlib::XDefaultScreen(display), visual_attribs.as_ptr(), &mut fbcount);

    glx::glXMakeCurrent(display, root, context);
}
```

And to create session info, we use following code:

```rust
pub fn xr_session_create_info(&self) -> xr::opengl::SessionCreateInfo{
    let visualid = unsafe{
        {*self.visual}.visualid as u32
    };
    xr::opengl::SessionCreateInfo::Xlib{
        x_display: self.display as *mut _,
        glx_fb_config: self.fb_config  as *mut _,
        glx_drawable: self.drawable,
        visualid: visualid,
        glx_context: self.context  as *mut _,
    }
}
```

After we get all the components, you can build an backend for glium. The example can be found here:

https://github.com/TheHellBox/SlashMania/blob/master/src/render/backend.rs