# Loop FAQ

## Community

### Who are you? Do you have anything to do with Loop?

I’m Dave. My socials are at [**https://dave.io**][dave-io] if you want them.

I have absolutely no association with Loop, have no interests in their success or failure, and do not receive any sort of kickbacks from them. I’m just a person to whom the Loop was advertised and I boggled a bit at the £1 price point.

### Is there anywhere people are getting together to talk about hacking this thing?

A Discord is coming. If you want updates, [drop your email address here][email-form].

## Ordering

### I have an email saying that it’ll be delayed!

So has everyone else who ordered after I posted on Threads. This is the text of the email -

> [!NOTE]
> 📥
>
> Hello Firstname
>
> Thanks for being part of our launch offer.
>
> Due to high demand, it may take longer than expected for your loop to reach you.
>
> We'll send you and email once your loop is on its way.
>
> Thanks,
>
> LoopDL

There is no reason to think it won’t turn up; it may just take longer.

### The price appears to be £95!

It went up.

We always thought that the £1 price point had to be limited, and this turned out to be true.

### Can I order one from `non-UK country`?

It’s UK only, from the UK site (https://www.loopdl.co.uk).

However it also appears to be sold, or via a subscription method, by the telecoms company behind it in South Africa - https://www.rain.co.za). They may also be available in other countries listed on the LoopDL site (Singapore, and Philippines).

There are services which will provide a UK mailing address and forward to you in another country, but you use those at your own risk. I can’t help with them.

### What are they thinking?

I emailed them.

> [!NOTE]
> 📤
>
> Hey! A couple of questions for a blog post. First, how long is the £1 pricing going to last? Second, what's your monetisation strategy? Purely the £25/mo data plan?
>
> The pricing is beyond aggressive and I'm curious what the thinking is behind it is.
>
> Thanks!

> [!NOTE]
> 📥
>
> Hi Dave
>
> Thanks so much for the email. We are happy to provide some context.
>
> Since we’re brand new to the UK market, our initial focus is to earn trust and show people what the loop can do.
>
> The £1 offer was a simple launch promotion to help get devices into customers’ hands quickly, and ran for about a week.
>
> We’ll continue to run different launch offers as we learn and scale. At this stage, early traction and real-world feedback are invaluable to us. So getting devices into hands will remain our key focus.
>
> We’d love to hear your impressions once you’ve had the chance to experience the product.
>
> Kind regards,
>
> LoopDL

### Is the data plan really separate? Do I own the device?

An email from them answers this.

> [!NOTE]
> 📥
>
> Good question - I know it can be confusing with subscriptions and devices.
>
> With loop there are two separate things:
>
> - The device itself is a one‑time purchase and is yours to keep.
> - The data plan is month‑to‑month and you can cancel it anytime.
>
> So if you cancel your subscription, you do not need to return your loop, unless you’re still within the 14‑day return window and want to send everything back for a refund.

### I can’t find where to cancel the data plan.

You need to **receive** and **activate** the device first.

You can then go to [**the new Manage page on their Web UI**][loop-manage] and cancel the data plan.

![Cancelling the mobile plan](images/mobile-plan.avif)

If you have any trouble, [**hit up their Support**][loop-support] and explain the problem. They will then call you back.

### When should I cancel the data plan?

If you don’t want it, cancel it as soon as possible. You’ll still have service for as long as the initial ‘trial’ provision gives you service - it just won’t renew.

## Device

### Can it be rooted?

[[It can!|Getting Root]]

### What network does it use?

Three.

They seem to resist talking about it, but the embedded eSIM definitely connects to network ID `23420` which is Three.

Other networks show unauthorised.

The public IP, at least when using the provisioning data on the loop, tracks back to Rain Pty Ltd (ZA).

### Does it have a SIM slot?

I don’t believe so. The data plan is deployed as an eSIM.

In principle it should be possible to overwrite this with your own eSIM, but that’s conjecture at this point.

I have a second device on the way to be torn down. If a SIM slot turns up, I’ll update this document. It definitely won’t be trivially accessible, though.

### Can I install software?

Yes. It’s genuinely best thought of as an Android 15 phone which happens to have a hefty speaker attached. Whatever you could do with a phone, you can do with the Loop.

It has the Play Store.

### What’s the spec?

Here’s a dump from [**AIDA64**][aida64]. Get ready, it's a long one; there's a reason this question is at the end.

```plaintext
<<< System >>>

Manufacturer: rainx
Model: theloop
Brand: rainx
Board: tb8791p1_64
Device: theloop
Hardware: mt6877
Platform: mt6877
Product: theloop
Installed RAM: 4 GB
Total Memory: 3635 MB
Available Memory: 1250 MB
Internal Storage Total Space: 47.87 GB
Internal Storage Free Space: 35.90 GB
Bluetooth Version: 5.2
Device Features: android.hardware.audio.low_latency
android.hardware.audio.output
android.hardware.bluetooth
android.hardware.bluetooth_le
android.hardware.camera
android.hardware.camera.any
android.hardware.camera.capability.manual_post_processing
android.hardware.camera.capability.manual_sensor
android.hardware.camera.front
android.hardware.camera.level.full
android.hardware.faketouch
android.hardware.hardware_keystore
android.hardware.keystore.app_attest_key
android.hardware.location
android.hardware.location.gps
android.hardware.location.network
android.hardware.microphone
android.hardware.nfc
android.hardware.nfc.any
android.hardware.nfc.hce
android.hardware.nfc.hcef
android.hardware.nfc.uicc
android.hardware.opengles.aep
android.hardware.ram.normal
android.hardware.screen.landscape
android.hardware.screen.portrait
android.hardware.se.omapi.uicc
android.hardware.security.model.compatible
android.hardware.sensor.accelerometer
android.hardware.sensor.light
android.hardware.telephony
android.hardware.telephony.calling
android.hardware.telephony.data
android.hardware.telephony.euicc
android.hardware.telephony.gsm
android.hardware.telephony.ims
android.hardware.telephony.messaging
android.hardware.telephony.radio.access
android.hardware.telephony.subscription
android.hardware.touchscreen
android.hardware.touchscreen.multitouch
android.hardware.touchscreen.multitouch.distinct
android.hardware.touchscreen.multitouch.jazzhand
android.hardware.usb.accessory
android.hardware.usb.host
android.hardware.vulkan.compute
android.hardware.vulkan.level
android.hardware.vulkan.version
android.hardware.wifi
android.hardware.wifi.direct
android.hardware.wifi.passpoint
android.software.activities_on_secondary_displays
android.software.adoptable_storage
android.software.app_enumeration
android.software.app_widgets
android.software.autofill
android.software.backup
android.software.cant_save_state
android.software.companion_device_setup
android.software.controls
android.software.credentials
android.software.cts
android.software.device_admin
android.software.device_id_attestation
android.software.device_lock
android.software.erofs
android.software.file_based_encryption
android.software.freeform_window_management
android.software.home_screen
android.software.incremental_delivery
android.software.input_methods
android.software.ipsec_tunnel_migration
android.software.ipsec_tunnels
android.software.live_wallpaper
android.software.managed_users
android.software.midi
android.software.opengles.deqp.level
android.software.picture_in_picture
android.software.print
android.software.secure_lock_screen
android.software.securely_removes_users
android.software.telecom
android.software.verified_boot
android.software.virtualization_framework
android.software.voice_recognizers
android.software.vulkan.deqp.level
android.software.webview
android.software.window_magnification
com.google.android.apps.dialer.SUPPORTED
com.google.android.contacts.feature.SIM_WRITE
com.google.android.feature.ASI
com.google.android.feature.D2D_CABLE_MIGRATION_FEATURE
com.google.android.feature.EEA_DEVICE
com.google.android.feature.EEA_V2_DEVICE
com.google.android.feature.GEMINI_EXPERIENCE
com.google.android.feature.GMSEXPRESS_PLUS_BUILD
com.google.android.feature.KIDS_HOME_EXPERIENCE
com.google.android.feature.PERSONAL_SAFETY
com.google.android.feature.TURBO_PRELOAD
com.google.android.feature.WELLBEING
com.google.android.paid.chrome
com.google.android.paid.search
com.mediatek.hardware.vow_dsp.riscv
com.nxp.mifare

<<< CPU >>>

SoC Model: MediaTek Dimensity 900 (MT6877)
Core Architecture: 6x ARM Cortex-A55 @ 2000 MHz
2x ARM Cortex-A78 @ 2400 MHz
Manufacturing Process: 6 nm
Instruction Set: 64-bit ARMv8-A
CPU Revision: r1p0
CPU Cores: 8
CPU Clock Range: 500 - 2400 MHz
Core 1 Clock: 2000 MHz
Core 2 Clock: 2000 MHz
Core 3 Clock: 2000 MHz
Core 4 Clock: 2000 MHz
Core 5 Clock: 2000 MHz
Core 6 Clock: 2000 MHz
Core 7 Clock: 2000 MHz
Core 8 Clock: 2000 MHz
Supported ABIs: arm64-v8a
Supported 64-bit ABIs: arm64-v8a
AES: Supported
ASIMD/NEON: Supported
PMULL: Supported
SHA1: Supported
SHA2: Supported

<<< Display >>>

Screen Resolution: 1080 × 1920
Screen Size: 68 mm × 122 mm
Screen Diagonal: 5.5 inches
Pixel Density: 401 dpi
xdpi / ydpi: 403 / 400 dpi
GPU Vendor: ARM
GPU Renderer: Mali-G68 MC4
Refresh Rate: 60 Hz
Default Orientation: Portrait
OpenGL ES Version: 3.2
GPU Version: OpenGL ES 3.2 v1.r49p1-03bet0.5f9a92adb22346da069f00be2943f72a.Iba9e1f53e8a0b631534505f1ee6bc0574
OpenGL ES Extensions: GL_EXT_debug_marker
GL_ARM_rgba8
GL_ARM_mali_shader_binary
GL_ARM_debug_assert
GL_OES_depth24
GL_OES_depth_texture
GL_OES_depth_texture_cube_map
GL_OES_packed_depth_stencil
GL_OES_rgb8_rgba8
GL_EXT_read_format_bgra
GL_OES_compressed_paletted_texture
GL_OES_compressed_ETC1_RGB8_texture
GL_OES_standard_derivatives
GL_OES_EGL_image
GL_OES_EGL_image_external
GL_OES_EGL_image_external_essl3
GL_OES_EGL_sync
GL_OES_texture_npot
GL_OES_vertex_half_float
GL_OES_required_internalformat
GL_OES_vertex_array_object
GL_OES_mapbuffer
GL_EXT_texture_format_BGRA8888
GL_EXT_texture_rg
GL_EXT_texture_type_2_10_10_10_REV
GL_OES_fbo_render_mipmap
GL_OES_element_index_uint
GL_EXT_shadow_samplers
GL_OES_texture_compression_astc
GL_KHR_texture_compression_astc_ldr
GL_KHR_texture_compression_astc_hdr
GL_KHR_texture_compression_astc_sliced_3d
GL_EXT_texture_compression_astc_decode_mode
GL_EXT_texture_compression_astc_decode_mode_rgb9e5
GL_KHR_debug
GL_EXT_occlusion_query_boolean
GL_EXT_disjoint_timer_query
GL_EXT_blend_minmax
GL_EXT_discard_framebuffer
GL_OES_get_program_binary
GL_OES_texture_3D
GL_EXT_texture_storage
GL_EXT_multisampled_render_to_texture
GL_EXT_multisampled_render_to_texture2
GL_OES_surfaceless_context
GL_OES_texture_stencil8
GL_EXT_shader_pixel_local_storage
GL_ARM_shader_framebuffer_fetch
GL_ARM_shader_framebuffer_fetch_depth_stencil
GL_ARM_mali_program_binary
GL_EXT_sRGB
GL_EXT_sRGB_write_control
GL_EXT_texture_sRGB_decode
GL_EXT_texture_sRGB_R8
GL_EXT_texture_sRGB_RG8
GL_KHR_blend_equation_advanced
GL_KHR_blend_equation_advanced_coherent
GL_OES_texture_storage_multisample_2d_array
GL_OES_shader_image_atomic
GL_EXT_robustness
GL_EXT_draw_buffers_indexed
GL_OES_draw_buffers_indexed
GL_EXT_texture_border_clamp
GL_OES_texture_border_clamp
GL_EXT_texture_cube_map_array
GL_OES_texture_cube_map_array
GL_OES_sample_variables
GL_OES_sample_shading
GL_OES_shader_multisample_interpolation
GL_EXT_shader_io_blocks
GL_OES_shader_io_blocks
GL_EXT_tessellation_shader
GL_OES_tessellation_shader
GL_EXT_primitive_bounding_box
GL_OES_primitive_bounding_box
GL_EXT_geometry_shader
GL_OES_geometry_shader
GL_ANDROID_extension_pack_es31a
GL_EXT_gpu_shader5
GL_OES_gpu_shader5
GL_EXT_texture_buffer
GL_OES_texture_buffer
GL_EXT_copy_image
GL_OES_copy_image
GL_EXT_shader_non_constant_global_initializers
GL_EXT_color_buffer_half_float
GL_EXT_unpack_subimage
GL_EXT_color_buffer_float
GL_EXT_float_blend
GL_EXT_YUV_target
GL_OVR_multiview
GL_OVR_multiview2
GL_OVR_multiview_multisampled_render_to_texture
GL_KHR_robustness
GL_KHR_robust_buffer_access_behavior
GL_EXT_draw_elements_base_vertex
GL_OES_draw_elements_base_vertex
GL_EXT_protected_textures
GL_EXT_buffer_storage
GL_EXT_external_buffer
GL_EXT_EGL_image_array
GL_EXT_clear_texture
GL_ARM_shader_core_properties
GL_EXT_texture_filter_anisotropic
GL_OES_texture_float_linear
GL_ARM_texture_unnormalized_coordinates
GL_EXT_shader_framebuffer_fetch
GL_EXT_clip_control
GL_EXT_polygon_offset_clamp

<<< Network >>>

<< Telephony >>
Phone Type: GSM
Network Operator Name: loop
Network Operator Code: 23420
Network Operator Country: United Kingdom
SIM Provider Name: loop
SIM Provider Code: 23420
SIM Provider Country: United Kingdom
SIM State: Ready
Network Type: Unknown
Data Connection State: Connected
Data Activity: None
Device Is Roaming: No
ICC Card: Present

<< Wi-Fi >>
State: Enabled
SSID: REDACTED
BSSID: 02:00:00:00:00:00
Hidden SSID: No
IPv4 Address: REDACTED
IPv6 Address: REDACTED
Signal Strength: -72 dBm (Low)
Link Speed: 104 Mbps
Frequency: 5180 MHz
Gateway: REDACTED
DNS1: REDACTED
DHCP Lease Duration: 10 minutes
5 GHz Band: Supported
Wi-Fi Aware: Not Supported
Wi-Fi Direct: Supported

<<< Battery >>>

Power Source: USB Port
Level: 98 %
Status: Discharging
Health: Good
Technology: Li-ion
Temperature: 30.3°C
Voltage: 4.274 V
Charge Counter: 2887 mAh
Discharge Rate: 1.80 mA
Charging Cycles: 1
Remaining Battery Time: N/A

<<< Android >>>

Android Version: 15 (Vanilla Ice Cream)
API Level: 35
Android Security Patch Level: 2025-10-05
Rooted Device: No
Android ID: REDACTED
Baseband: MOLY.NR15.R3.MP.V228.P1
Build ID: THELOOP.EEA25112001U
Codename: REL
Fingerprint: rainx/theloop/theloop:15/AP3A.240905.015.A2/1762747989:user/release-keys
ID: AP3A.240905.015.A2
Incremental: 1762747989
Java Runtime Version: Android Runtime 0.9
Java VM Version: ART 2.1.0
Java VM Heap Size: 256 MB
Kernel Architecture: aarch64
Kernel Version: 6.6.66-android15-8-g9b6ad5b4b813-ab13433063-4k
Tags: release-keys
Type: user
Google Play Services Version: 25.24.31 (260400-772615181)
Huawei Mobile Services Version: < Not Present >
OpenSSL Version: OpenSSL 1.1.1 (compatible; BoringSSL)
ZLib Version: 1.3.0.1-motley
ICU CLDR Version: 45.0
ICU Library Version: 75.1
ICU Unicode Version: 15.1
Android Language: English (United Kingdom)
Configured Time Zone: Greenwich Mean Time (UTC+00:00)
UpTime: 00:09:03

<<< Devices >>>

<< Rear-Facing Camera >>
Resolution: 8.0 MP (3264 × 2448)
Video Resolution: 6.0 MP (3264 × 1840)
Focal Length: 3.81 mm
Focus Modes: fixed, infinity
Video Snapshot: Not Supported
Video Stabilization: Supported
Zoom: Supported
Smooth Zoom: Not Supported
Auto Exposure Locking: Supported
Auto White Balance Locking: Supported
Flash: Supported

<< Front-Facing Camera >>
Resolution: 8.0 MP (3264 × 2448)
Video Resolution: 6.0 MP (3264 × 1840)
Focal Length: 3.81 mm
Focus Modes: fixed, infinity
Video Snapshot: Not Supported
Video Stabilization: Supported
Zoom: Supported
Smooth Zoom: Not Supported
Auto Exposure Locking: Supported
Auto White Balance Locking: Supported
Flash: Not Supported

<< Vulkan Device - Mali-G68 MC4 >>
Device Name: Mali-G68 MC4
Device Type: Integrated GPU
Device UUID: REDACTED
Device ID: REDACTED
Memory Size: 3697828 KB
Max 1D Image Size: 16384
Max 2D Image Size: 16384 x 16384
Max 3D Image Size: 16384 x 16384 x 16384
Max Cube Image Size: 16384 x 16384
Max Image Layers: 4096
Max Texel Buffer Elements: 268435456
Max Push Constants Size: 256 bytes
Max Memory Allocation Count: 16384
Buffer Image Granularity: 1 bytes
Max Bound Descriptor Sets: 7
Max Per-Stage Descriptor Samplers: 500000
Max Per-Stage Descriptor Uniform Buffers: 500000
Max Per-Stage Descriptor Storage Buffers: 500000
Max Per-Stage Descriptor Sampled Images: 500000
Max Per-Stage Descriptor Storage Images: 500000
Max Per-Stage Descriptor Input Attachments: 9
Max Per-Stage Resources: 500000
Max Descriptor Set Samplers: 500000
Max Descriptor Set Uniform Buffers: 500000
Max Descriptor Set Dynamic Uniform Buffers: 32
Max Descriptor Set Storage Buffers: 500000
Max Descriptor Set Dynamic Storage Buffers: 32
Max Descriptor Set Sampled Images: 500000
Max Descriptor Set Storage Images: 500000
Max Descriptor Set Input Attachments: 9
Max Vertex Input Attributes: 32
Max Vertex Input Bindings: 32
MaxVertex Input Attribute Offset: 2047
Max Vertex Input Binding Stride: 2048
Max Vertex Output Components: 128
Max Tesselation Generation Level: 64
Max Tesselation Patch Size: 32
Max Tesselation Control Per-Vertex Input Components: 128
Max Tesselation Control Per-Vertex Output Components: 128
Max Tesselation Control Per-Patch Output Components: 120
Max Tesselation Control Total Output Components: 4096
Max Tesselation Evaluation Input Components: 128
Max Tesselation Evaluation Output Components: 128
Max Geometry Shader Invocations: 32
Max Geometry Input Components: 128
Max Geometry Output Components: 128
Max Geometry Output Vertices: 256
Max Geometry Total Output Components: 2048
Max Fragment Input Components: 128
Max Fragment Output Attachments: 8
Max Fragment DualSrc Attachments: 8
Max Fragment Combined Output Resources: 1000008
Max Compute Shared Memory Size: 32 KB
Max Compute Work Group Invocations: 512
Max Compute Work Group Size: X: 512, Y: 512, Z: 512
Subpixel Precision Bits: 8
Subtexel Precision Bits: 8
Mipmap Precision Bits: 8
Max Draw Indexed Index Value: 4294967295
Max Draw Indirect Count: 1
Max Sampler LOD Bias: 126.000000
Max Sampler Anisotropy: 16.000000
Max Viewports: 1
Max Viewport Size: 16384 x 16384
Viewport Bounds Range: -32768.000000 ... 32767.000000
Min Memory Map Alignment: 64 bytes
Min Texel Buffer Offset Alignment: 64 bytes
Min Uniform Buffer Offset Alignment: 16 bytes
Min Storage Buffer Offset Alignment: 64 bytes
Min / Max Texel Offset: -8 / 7
Min / Max Texel Gather Offset: -8 / 7
Min / Max Interpolation Offset: -0.500000 / 0.437500
Subpixel Interpolation Offset Bits: 4
Max Framebuffer Size: 16384 x 16384
Max Framebuffer Layers: 256
Framebuffer Color Sample Counts: 0x0000000D
Framebuffer Depth Sample Counts: 0x0000000D
Framebuffer Stencil Sample Counts: 0x0000000D
Framebuffer No Attachments Sample Counts: 0x0000001D
Max Color Attachments: 8
Sampled Image Color Sample Counts: 0x0000000D
Sampled Image Integer Sample Counts: 0x0000000D
Sampled Image Depth Sample Counts: 0x0000000D
Sampled Image Stencil Sample Counts: 0x0000000D
Storage Image Sample Counts: 0x00000001
Max Sample Mask Words: 1
Timestamp Period: 76.923080 ns
Discrete Queue Priorities: 2
Point Size Range: 1.000000 ... 1024.000000
Line Width Range: 1.000000 ... 4095.937500
Point Size Granularity: 0.062500
Line Width Granularity: 0.062500
Optimal Buffer Copy Offset Alignment: 64 bytes
Optimal Buffer Copy Row Pitch Alignment: 64 bytes
Non-Coherent Atom Size: 64 bytes
Driver Version: 49.1.0
API Version: 1.3.278
Vulkan Library: /system/lib64/libvulkan.so
Alpha To One: Not Supported
Anisotropic Filtering: Supported
ASTC LDR Texture Compression: Supported
BC Texture Compression: Not Supported
Depth Bias Clamping: Supported
Depth Bounds Tests: Not Supported
Depth Clamping: Supported
Draw Indirect First Instance: Supported
Dual Source Blend Operations: Supported
ETC2 and EAC Texture Compression: Supported
Fragment Stores and Atomics: Supported
Full Draw Index Uint32: Supported
Geometry Shader: Supported
Image Cube Array: Supported
Independent Blend: Supported
Inherited Queries: Not Supported
Large Points: Supported
Logic Operations: Supported
Multi-Draw Indirect: Not Supported
Multi Viewport: Not Supported
Occlusion Query Precise: Supported
Pipeline Statistics Query: Not Supported
Point and Wireframe Fill Modes: Not Supported
Robust Buffer Access: Supported
Sample Rate Shading: Supported
Shader Clip Distance: Not Supported
Shader Cull Distance: Not Supported
Shader Float64: Not Supported
Shader Image Gather Extended: Supported
Shader Int16: Supported
Shader Int64: Supported
Shader Resource Min LOD: Not Supported
Shader Resource Residency: Not Supported
Shader Sampled Image Array Dynamic Indexing: Supported
Shader Storage Buffer Array Dynamic Indexing: Supported
Shader Storage Image Array Dynamic Indexing: Supported
Shader Storage Image Extended Formats: Supported
Shader Storage Image Multisample: Not Supported
Shader Storage Image Read Without Format: Supported
Shader Storage Image Write Without Format: Supported
Shader Tesselation and Geometry Point Size: Not Supported
Shader Uniform Buffer Array Dynamic Indexing: Supported
Sparse Binding: Not Supported
Sparse Residency 2 Samples: Not Supported
Sparse Residency 4 Samples: Not Supported
Sparse Residency 8 Samples: Not Supported
Sparse Residency 16 Samples: Not Supported
Sparse Residency Aliased: Not Supported
Sparse Residency Aligned Mip Size: No
Sparse Residency Buffer: Not Supported
Sparse Residency Image 2D: Not Supported
Sparse Residency Image 3D: Not Supported
Sparse Residency Non-Resident Strict: No
Sparse Residency Standard 2D Block Shape: No
Sparse Residency Standard 2D Multisample Block Shape: No
Sparse Residency Standard 3D Block Shape: No
Standard Sample Locations: Yes
Strict Line Rasterization: Yes
Tesselation Shader: Supported
Timestamps on All Graphics and Compute Queues: Supported
Variable Multisample Rate: Not Supported
Vertex Pipeline Stores and Atomics: Not Supported
Wide Lines: Supported
Device Extensions: VK_KHR_incremental_present
VK_KHR_shared_presentable_image
VK_GOOGLE_display_timing
VK_EXT_image_compression_control
VK_EXT_image_compression_control_swapchain
VK_EXT_swapchain_maintenance1
VK_KHR_16bit_storage
VK_KHR_8bit_storage
VK_KHR_bind_memory2
VK_KHR_buffer_device_address
VK_KHR_create_renderpass2
VK_KHR_copy_commands2
VK_KHR_dedicated_allocation
VK_KHR_depth_stencil_resolve
VK_KHR_descriptor_update_template
VK_KHR_device_group
VK_KHR_driver_properties
VK_KHR_dynamic_rendering
VK_EXT_dynamic_rendering_unused_attachments
VK_EXT_extended_dynamic_state
VK_EXT_extended_dynamic_state2
VK_EXT_extended_dynamic_state3
VK_EXT_vertex_input_dynamic_state
VK_KHR_external_fence
VK_KHR_external_fence_fd
VK_KHR_external_memory
VK_KHR_external_memory_fd
VK_KHR_external_semaphore
VK_KHR_external_semaphore_fd
VK_KHR_format_feature_flags2
VK_KHR_get_memory_requirements2
VK_KHR_global_priority
VK_KHR_image_format_list
VK_KHR_imageless_framebuffer
VK_KHR_index_type_uint8
VK_KHR_line_rasterization
VK_KHR_load_store_op_none
VK_KHR_maintenance1
VK_KHR_maintenance2
VK_KHR_maintenance3
VK_KHR_maintenance4
VK_KHR_maintenance5
VK_KHR_maintenance6
VK_KHR_map_memory2
VK_KHR_multiview
VK_KHR_relaxed_block_layout
VK_KHR_sampler_mirror_clamp_to_edge
VK_KHR_sampler_ycbcr_conversion
VK_KHR_separate_depth_stencil_layouts
VK_KHR_shader_draw_parameters
VK_KHR_shader_float16_int8
VK_KHR_shader_float_controls
VK_KHR_shader_float_controls2
VK_KHR_shader_integer_dot_product
VK_KHR_shader_subgroup_rotate
VK_KHR_shader_non_semantic_info
VK_KHR_shader_subgroup_extended_types
VK_KHR_shader_quad_control
VK_KHR_spirv_1_4
VK_GOOGLE_decorate_string
VK_GOOGLE_user_type
VK_KHR_storage_buffer_storage_class
VK_KHR_timeline_semaphore
VK_KHR_uniform_buffer_standard_layout
VK_KHR_variable_pointers
VK_KHR_vulkan_memory_model
VK_KHR_zero_initialize_workgroup_memory
VK_EXT_astc_decode_mode
VK_EXT_depth_clamp_zero_one
VK_EXT_device_address_binding_report
VK_EXT_device_fault
VK_EXT_calibrated_timestamps
VK_KHR_calibrated_timestamps
VK_EXT_debug_marker
VK_EXT_descriptor_indexing
VK_EXT_fragment_density_map
VK_EXT_fragment_density_map2
VK_EXT_global_priority
VK_EXT_global_priority_query
VK_EXT_host_query_reset
VK_EXT_image_robustness
VK_EXT_image_2d_view_of_3d
VK_EXT_image_sliced_view_of_3d
VK_EXT_index_type_uint8
VK_EXT_inline_uniform_block
VK_EXT_line_rasterization
VK_EXT_load_store_op_none
VK_EXT_pipeline_creation_cache_control
VK_EXT_pipeline_creation_feedback
VK_EXT_pipeline_robustness
VK_EXT_primitives_generated_query
VK_EXT_primitive_topology_list_restart
VK_EXT_private_data
VK_EXT_provoking_vertex
VK_EXT_queue_family_foreign
VK_EXT_shader_image_atomic_int64
VK_KHR_shader_atomic_int64
VK_EXT_device_memory_report
VK_ARM_rasterization_order_attachment_access
VK_EXT_rasterization_order_attachment_access
VK_EXT_scalar_block_layout
VK_EXT_separate_stencil_usage
VK_EXT_subgroup_size_control
VK_EXT_texture_compression_astc_hdr
VK_EXT_shader_subgroup_ballot
VK_EXT_shader_subgroup_vote
VK_EXT_texel_buffer_alignment
VK_EXT_transform_feedback
VK_KHR_vertex_attribute_divisor
VK_KHR_shader_subgroup_uniform_control_flow
VK_EXT_external_memory_dma_buf
VK_EXT_image_drm_format_modifier
VK_EXT_custom_border_color
VK_EXT_border_color_swizzle
VK_ANDROID_external_memory_android_hardware_buffer
VK_KHR_swapchain
VK_EXT_multisampled_render_to_single_sampled
VK_ARM_shader_core_builtins
VK_KHR_shader_terminate_invocation
VK_EXT_shader_demote_to_helper_invocation
VK_EXT_subpass_merge_feedback
VK_EXT_rgba10x6_formats
VK_EXT_4444_formats
VK_KHR_synchronization2
VK_EXT_frame_boundary
VK_EXT_pipeline_protected_access
VK_EXT_shader_tile_image
VK_EXT_legacy_dithering
VK_EXT_external_memory_acquire_unmodified
VK_EXT_tooling_info
VK_ARM_shader_core_properties
VK_EXT_depth_clip_enable
VK_ANDROID_external_format_resolve
VK_KHR_push_descriptor
VK_KHR_shader_expect_assume
VK_KHR_shader_maximal_reconvergence
VK_KHR_dynamic_rendering_local_read
Instance Extensions: VK_KHR_surface
VK_KHR_surface_protected_capabilities
VK_KHR_android_surface
VK_EXT_swapchain_colorspace
VK_KHR_get_surface_capabilities2
VK_GOOGLE_surfaceless_query
VK_EXT_surface_maintenance1
VK_KHR_device_group_creation
VK_KHR_external_fence_capabilities
VK_KHR_external_memory_capabilities
VK_KHR_external_semaphore_capabilities
VK_KHR_get_physical_device_properties2
VK_EXT_debug_report
VK_EXT_debug_utils

No USB devices found.
No OpenCL devices found.
No CUDA devices found.
No PCI devices found.

<<< Thermal >>>

Battery: 30.3°C

<<< Sensors >>>

ACCELEROMETER:
LIGHT:

<<< Apps >>>

AIDA64: com.finalwire.aida64(v2.12)
Podcast Addict: com.bambuna.podcastaddict(v2025.11.1)
VLC: org.videolan.vlc(v3.6.5)

<<< Codecs >>>

c2.android.aac.decoder: audio/mp4a-latm
OMX.google.aac.decoder: audio/mp4a-latm
c2.android.aac.encoder: audio/mp4a-latm
OMX.google.aac.encoder: audio/mp4a-latm
c2.android.amrnb.decoder: audio/3gpp
OMX.google.amrnb.decoder: audio/3gpp
c2.android.amrnb.encoder: audio/3gpp
OMX.google.amrnb.encoder: audio/3gpp
c2.android.amrwb.decoder: audio/amr-wb
OMX.google.amrwb.decoder: audio/amr-wb
c2.android.amrwb.encoder: audio/amr-wb
OMX.google.amrwb.encoder: audio/amr-wb
c2.android.flac.decoder: audio/flac
OMX.google.flac.decoder: audio/flac
c2.android.flac.encoder: audio/flac
OMX.google.flac.encoder: audio/flac
c2.android.g711.alaw.decoder: audio/g711-alaw
OMX.google.g711.alaw.decoder: audio/g711-alaw
c2.android.g711.mlaw.decoder: audio/g711-mlaw
OMX.google.g711.mlaw.decoder: audio/g711-mlaw
c2.android.mp3.decoder: audio/mpeg
OMX.google.mp3.decoder: audio/mpeg
c2.android.opus.decoder: audio/opus
OMX.google.opus.decoder: audio/opus
c2.android.opus.encoder: audio/opus
c2.android.raw.decoder: audio/raw
OMX.google.raw.decoder: audio/raw
c2.android.vorbis.decoder: audio/vorbis
OMX.google.vorbis.decoder: audio/vorbis
c2.mtk.avc.decoder: video/avc
OMX.MTK.VIDEO.DECODER.AVC: video/avc
c2.mtk.avc.encoder: video/avc
OMX.MTK.VIDEO.ENCODER.AVC: video/avc
c2.mtk.h263.decoder: video/3gpp
OMX.MTK.VIDEO.DECODER.H263: video/3gpp
c2.mtk.heif.decoder: image/vnd.android.heic
OMX.MTK.VIDEO.DECODER.HEIF: image/vnd.android.heic
c2.mtk.heif.encoder: image/vnd.android.heic
OMX.MTK.VIDEO.ENCODER.HEIF: image/vnd.android.heic
c2.mtk.hevc.decoder: video/hevc
OMX.MTK.VIDEO.DECODER.HEVC: video/hevc
c2.mtk.hevc.encoder: video/hevc
OMX.MTK.VIDEO.ENCODER.HEVC: video/hevc
c2.mtk.mpeg2.decoder: video/mpeg2
OMX.MTK.VIDEO.DECODER.MPEG2: video/mpeg2
c2.mtk.mpeg4.decoder: video/mp4v-es
OMX.MTK.VIDEO.DECODER.MPEG4: video/mp4v-es
c2.mtk.vp9.decoder: video/x-vnd.on2.vp9
OMX.MTK.VIDEO.DECODER.VP9: video/x-vnd.on2.vp9
c2.mtk.vpx.decoder: video/x-vnd.on2.vp8
OMX.MTK.VIDEO.DECODER.VPX: video/x-vnd.on2.vp8
c2.android.av1-dav1d.decoder: video/av01
c2.android.av1.encoder: video/av01
c2.android.avc.decoder: video/avc
OMX.google.h264.decoder: video/avc
c2.android.avc.encoder: video/avc
OMX.google.h264.encoder: video/avc
c2.android.h263.decoder: video/3gpp
OMX.google.h263.decoder: video/3gpp
c2.android.h263.encoder: video/3gpp
OMX.google.h263.encoder: video/3gpp
c2.android.hevc.decoder: video/hevc
OMX.google.hevc.decoder: video/hevc
c2.android.hevc.encoder: video/hevc
c2.android.mpeg4.decoder: video/mp4v-es
OMX.google.mpeg4.decoder: video/mp4v-es
c2.android.mpeg4.encoder: video/mp4v-es
OMX.google.mpeg4.encoder: video/mp4v-es
c2.android.vp8.decoder: video/x-vnd.on2.vp8
OMX.google.vp8.decoder: video/x-vnd.on2.vp8
c2.android.vp8.encoder: video/x-vnd.on2.vp8
OMX.google.vp8.encoder: video/x-vnd.on2.vp8
c2.android.vp9.decoder: video/x-vnd.on2.vp9
OMX.google.vp9.decoder: video/x-vnd.on2.vp9
c2.android.av1.decoder: video/av01

<<< Directories >>>

Data: /data
Root: /system
Java Home: /apex/com.android.art
Download/Cache Content: /data/cache

<< External Storage >>
Primary External Storage: /storage/emulated/0
External Files #1: /storage/emulated/0/Android/data/com.finalwire.aida64/files
Alarms: /storage/emulated/0/Alarms
DCIM: /storage/emulated/0/DCIM
Documents: /storage/emulated/0/Documents
Downloads: /storage/emulated/0/Download
Movies: /storage/emulated/0/Movies
Music: /storage/emulated/0/Music
Notifications: /storage/emulated/0/Notifications
Pictures: /storage/emulated/0/Pictures
Podcasts: /storage/emulated/0/Podcasts
Ringtones: /storage/emulated/0/Ringtones

<< Mount Points >>
/: Device: /dev/block/dm-14
File System: erofs
Read-Only
/dev: Device: tmpfs
File System: tmpfs
Read-Write
/dev/pts: Device: devpts
File System: devpts
Read-Write
/dev/blkio: Device: none
File System: cgroup
Read-Write
/dev/cpuctl: Device: none
File System: cgroup
Read-Write
/dev/cpuset: Device: none
File System: cgroup
Read-Write
/dev/memcg: Device: none
File System: cgroup
Read-Write
/dev/binderfs: Device: binder
File System: binder
Read-Write
/dev/usb-ffs/adb: Device: adb
File System: functionfs
Read-Write
/dev/usb-ffs/mtp: Device: mtp
File System: functionfs
Read-Write
/dev/usb-ffs/ptp: Device: ptp
File System: functionfs
Read-Write
/proc: Device: proc
File System: proc
Read-Write
/sys: Device: sysfs
File System: sysfs
Read-Write
/sys/fs/selinux: Device: selinuxfs
File System: selinuxfs
Read-Write
/sys/fs/cgroup: Device: none
File System: cgroup2
Read-Write
/sys/kernel/tracing: Device: tracefs
File System: tracefs
Read-Write
/sys/fs/fuse/connections: Device: none
File System: fusectl
Read-Write
/sys/fs/bpf: Device: bpf
File System: bpf
Read-Write
/sys/fs/pstore: Device: pstore
File System: pstore
Read-Write
/mnt: Device: tmpfs
File System: tmpfs
Read-Write
/mnt/installer: Device: tmpfs
File System: tmpfs
Read-Write
/mnt/installer/0/emulated: Device: /dev/fuse
File System: fuse
Read-Write
/mnt/androidwritable: Device: tmpfs
File System: tmpfs
Read-Write
/mnt/androidwritable/0/emulated: Device: /dev/fuse
File System: fuse
Read-Write
/mnt/vendor/protect_f: Device: /dev/block/mmcblk0p15
File System: ext4
Read-Write
/mnt/vendor/protect_s: Device: /dev/block/mmcblk0p16
File System: ext4
Read-Write
/mnt/vendor/nvdata: Device: /dev/block/mmcblk0p6
File System: ext4
Read-Write
/mnt/vendor/nvcfg: Device: /dev/block/mmcblk0p5
File System: ext4
Read-Write
/mnt/vendor/persist: Device: /dev/block/mmcblk0p14
File System: ext4
Read-Write
/mnt/user/0/emulated: Device: /dev/fuse
File System: fuse
Read-Write
/mnt/pass_through/0/emulated: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/metadata: Device: /dev/block/mmcblk0p13
File System: f2fs
Read-Write
/system_ext: Device: /dev/block/dm-15
File System: erofs
Read-Only
/vendor: Device: /dev/block/dm-16
File System: erofs
Read-Only
/product: Device: /dev/block/dm-17
File System: erofs
Read-Only
/vendor_dlkm: Device: /dev/block/dm-18
File System: erofs
Read-Only
/odm_dlkm: Device: /dev/block/dm-19
File System: erofs
Read-Only
/system_dlkm: Device: /dev/block/dm-20
File System: erofs
Read-Only
/apex: Device: tmpfs
File System: tmpfs
Read-Write
/apex/com.android.nfcservices@352090000: Device: /dev/block/loop3
File System: ext4
Read-Only
/apex/com.android.profiling@352090000: Device: /dev/block/loop4
File System: ext4
Read-Only
/apex/com.android.profiling: Device: /dev/block/loop4
File System: ext4
Read-Only
/apex/com.android.nfcservices: Device: /dev/block/loop3
File System: ext4
Read-Only
/apex/com.android.vndk.v31@1: Device: /dev/block/loop15
File System: ext4
Read-Only
/apex/com.android.runtime@1: Device: /dev/block/loop12
File System: ext4
Read-Only
/apex/com.android.virt@2: Device: /dev/block/loop7
File System: ext4
Read-Only
/apex/com.android.vndk.v31: Device: /dev/block/loop15
File System: ext4
Read-Only
/apex/com.android.virt: Device: /dev/block/loop7
File System: ext4
Read-Only
/apex/com.android.runtime: Device: /dev/block/loop12
File System: ext4
Read-Only
/apex/com.android.vndk.v34@1: Device: /dev/block/loop6
File System: ext4
Read-Only
/apex/com.android.wifi@352090000: Device: /dev/block/loop10
File System: ext4
Read-Only
/apex/com.android.devicelock@1: Device: /dev/block/loop14
File System: ext4
Read-Only
/apex/com.android.wifi: Device: /dev/block/loop10
File System: ext4
Read-Only
/apex/com.android.devicelock: Device: /dev/block/loop14
File System: ext4
Read-Only
/apex/com.android.vndk.v34: Device: /dev/block/loop6
File System: ext4
Read-Only
/apex/com.android.apex.cts.shim@1: Device: /dev/block/loop5
File System: ext4
Read-Only
/apex/com.android.apex.cts.shim: Device: /dev/block/loop5
File System: ext4
Read-Only
/apex/com.android.vndk.v33@1: Device: /dev/block/loop20
File System: ext4
Read-Only
/apex/com.google.android.widevine@190241014: Device: /dev/block/loop18
File System: ext4
Read-Only
/apex/com.android.hardware.cas@1: Device: /dev/block/loop16
File System: ext4
Read-Only
/apex/com.android.btservices@352090000: Device: /dev/block/loop11
File System: ext4
Read-Only
/apex/com.google.android.widevine: Device: /dev/block/loop18
File System: ext4
Read-Only
/apex/com.android.compos@2: Device: /dev/block/loop21
File System: ext4
Read-Only
/apex/com.android.hardware.cas: Device: /dev/block/loop16
File System: ext4
Read-Only
/apex/com.android.vndk.v33: Device: /dev/block/loop20
File System: ext4
Read-Only
/apex/com.android.i18n@1: Device: /dev/block/loop9
File System: ext4
Read-Only
/apex/com.android.i18n: Device: /dev/block/loop9
File System: ext4
Read-Only
/apex/com.android.rkpd@352090000: Device: /dev/block/loop17
File System: ext4
Read-Only
/apex/com.android.compos: Device: /dev/block/loop21
File System: ext4
Read-Only
/apex/com.android.btservices: Device: /dev/block/loop11
File System: ext4
Read-Only
/apex/com.android.rkpd: Device: /dev/block/loop17
File System: ext4
Read-Only
/apex/com.android.os.statsd@360527520: Device: /dev/block/dm-32
File System: ext4
Read-Only
/apex/com.android.os.statsd: Device: /dev/block/dm-32
File System: ext4
Read-Only
/apex/com.android.tzdata@360527580: Device: /dev/block/dm-51
File System: ext4
Read-Only
/apex/com.android.tzdata: Device: /dev/block/dm-51
File System: ext4
Read-Only
/apex/com.google.mainline.primary.libs@351165000: Device: /dev/block/loop22
File System: ext4
Read-Only
/apex/com.android.neuralnetworks@360527560: Device: /dev/block/dm-42
File System: ext4
Read-Only
/apex/com.android.adservices@360650020: Device: /dev/block/dm-46
File System: ext4
Read-Only
/apex/com.android.neuralnetworks: Device: /dev/block/dm-42
File System: ext4
Read-Only
/apex/com.android.adservices: Device: /dev/block/dm-46
File System: ext4
Read-Only
/apex/com.android.appsearch@360673380: Device: /dev/block/dm-58
File System: ext4
Read-Only
/apex/com.android.ondevicepersonalization@360659040: Device: /dev/block/dm-28
File System: ext4
Read-Only
/apex/com.android.appsearch: Device: /dev/block/dm-58
File System: ext4
Read-Only
/apex/com.android.conscrypt@360527560: Device: /dev/block/dm-52
File System: ext4
Read-Only
/apex/com.android.ondevicepersonalization: Device: /dev/block/dm-28
File System: ext4
Read-Only
/apex/com.android.cellbroadcast@360671160: Device: /dev/block/dm-43
File System: ext4
Read-Only
/apex/com.android.configinfrastructure@360527560: Device: /dev/block/dm-38
File System: ext4
Read-Only
/apex/com.android.ipsec@360527560: Device: /dev/block/dm-35
File System: ext4
Read-Only
/apex/com.android.uwb@360527560: Device: /dev/block/dm-39
File System: ext4
Read-Only
/apex/com.android.media@360673340: Device: /dev/block/dm-34
File System: ext4
Read-Only
/apex/com.android.conscrypt: Device: /dev/block/dm-52
File System: ext4
Read-Only
/apex/com.android.configinfrastructure: Device: /dev/block/dm-38
File System: ext4
Read-Only
/apex/com.android.extservices@360671263: Device: /dev/block/dm-40
File System: ext4
Read-Only
/apex/com.android.media.swcodec@360673340: Device: /dev/block/dm-56
File System: ext4
Read-Only
/apex/com.android.ipsec: Device: /dev/block/dm-35
File System: ext4
Read-Only
/apex/com.android.media: Device: /dev/block/dm-34
File System: ext4
Read-Only
/apex/com.android.uwb: Device: /dev/block/dm-39
File System: ext4
Read-Only
/apex/com.android.media.swcodec: Device: /dev/block/dm-56
File System: ext4
Read-Only
/apex/com.android.healthfitness@360667100: Device: /dev/block/dm-36
File System: ext4
Read-Only
/apex/com.android.cellbroadcast: Device: /dev/block/dm-43
File System: ext4
Read-Only
/apex/com.android.extservices: Device: /dev/block/dm-40
File System: ext4
Read-Only
/apex/com.android.healthfitness: Device: /dev/block/dm-36
File System: ext4
Read-Only
/apex/com.android.adbd@360527560: Device: /dev/block/dm-55
File System: ext4
Read-Only
/apex/com.android.mediaprovider@360673340: Device: /dev/block/dm-29
File System: ext4
Read-Only
/apex/com.android.mediaprovider: Device: /dev/block/dm-29
File System: ext4
Read-Only
/apex/com.android.adbd: Device: /dev/block/dm-55
File System: ext4
Read-Only
/apex/com.android.permission@360673420: Device: /dev/block/dm-27
File System: ext4
Read-Only
/apex/com.android.permission: Device: /dev/block/dm-27
File System: ext4
Read-Only
/apex/com.android.resolv@360671160: Device: /dev/block/dm-25
File System: ext4
Read-Only
/apex/com.android.sdkext@360655020: Device: /dev/block/dm-23
File System: ext4
Read-Only
/apex/com.android.art@360529000: Device: /dev/block/dm-41
File System: ext4
Read-Only
/apex/com.android.tethering@360671220: Device: /dev/block/dm-22
File System: ext4
Read-Only
/apex/com.android.resolv: Device: /dev/block/dm-25
File System: ext4
Read-Only
/apex/com.android.sdkext: Device: /dev/block/dm-23
File System: ext4
Read-Only
/apex/com.android.art: Device: /dev/block/dm-41
File System: ext4
Read-Only
/apex/com.android.tethering: Device: /dev/block/dm-22
File System: ext4
Read-Only
/apex/com.android.scheduling@360527560: Device: /dev/block/dm-24
File System: ext4
Read-Only
/apex/com.android.scheduling: Device: /dev/block/dm-24
File System: ext4
Read-Only
/apex/apex-info-list.xml: Device: tmpfs
File System: tmpfs
Read-Write
/bootstrap-apex: Device: tmpfs
File System: tmpfs
Read-Write
/bootstrap-apex/com.android.runtime@1: Device: /dev/block/loop2
File System: ext4
Read-Only
/bootstrap-apex/com.android.tzdata@360527580: Device: /dev/block/loop0
File System: ext4
Read-Only
/bootstrap-apex/com.android.i18n@1: Device: /dev/block/loop1
File System: ext4
Read-Only
/bootstrap-apex/com.android.tzdata: Device: /dev/block/loop0
File System: ext4
Read-Only
/bootstrap-apex/com.android.runtime: Device: /dev/block/loop2
File System: ext4
Read-Only
/bootstrap-apex/com.android.i18n: Device: /dev/block/loop1
File System: ext4
Read-Only
/bootstrap-apex/apex-info-list.xml: Device: tmpfs
File System: tmpfs
Read-Write
/linkerconfig: Device: tmpfs
File System: tmpfs
Read-Write
/linkerconfig: Device: tmpfs
File System: tmpfs
Read-Write
/tmp: Device: tmpfs
File System: tmpfs
Read-Write
/config: Device: none
File System: configfs
Read-Write
/data: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data/user/0: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror: Device: tmpfs
File System: tmpfs
Read-Write
/data_mirror/data_ce/null: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror/data_ce/null/0: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror/data_de/null: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror/misc_ce/null: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror/misc_de/null: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror/storage_area: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror/cur_profiles: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data_mirror/ref_profiles: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/storage: Device: tmpfs
File System: tmpfs
Read-Write
/storage/emulated: Device: /dev/fuse
File System: fuse
Read-Write
/data/data: Device: tmpfs
File System: tmpfs
Read-Write
/data/user: Device: tmpfs
File System: tmpfs
Read-Write
/data/user_de: Device: tmpfs
File System: tmpfs
Read-Write
/data/user_de/0/com.finalwire.aida64: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data/data/com.finalwire.aida64: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data/user_de/0/com.google.android.gms: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data/data/com.google.android.gms: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data/misc/profiles/cur: Device: tmpfs
File System: tmpfs
Read-Write
/data/misc/profiles/ref: Device: tmpfs
File System: tmpfs
Read-Write
/data/misc/profiles/cur/0/com.finalwire.aida64: Device: /dev/block/dm-61
File System: f2fs
Read-Write
/data/misc/profiles/ref/com.finalwire.aida64: Device: /dev/block/dm-61
File System: f2fs
Read-Write

<<< System Files >>>

Buddy Info: /proc/buddyinfo
Build Properties: /system/build.prop
Character & Block Devices: /proc/devices
Command Line: /proc/cmdline
CPU Information: /proc/cpuinfo
Execution Domains: /proc/execdomains
File Systems: /proc/filesystems
Hosts: /system/etc/hosts
Interrupts: /proc/interrupts
Input Devices: /proc/bus/input/devices
I/O Ports: /proc/ioports
Kernel Version: /proc/version
Load Average: /proc/loadavg
Locked Files: /proc/locks
Memory Information: /proc/meminfo
Memory Map: /proc/iomem
Misc Drivers: /proc/misc
Partitions: /proc/partitions
PCI Devices: /proc/bus/pci/devices
Slab Info: /proc/slabinfo
Statistics: /proc/stat
Swap Spaces: /proc/swaps

<<< /proc/cpuinfo >>>

processor : 0
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x2
CPU part : 0xd05
CPU revision : 0

processor : 1
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x2
CPU part : 0xd05
CPU revision : 0

processor : 2
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x2
CPU part : 0xd05
CPU revision : 0

processor : 3
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x2
CPU part : 0xd05
CPU revision : 0

processor : 4
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x2
CPU part : 0xd05
CPU revision : 0

processor : 5
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x2
CPU part : 0xd05
CPU revision : 0

processor : 6
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x1
CPU part : 0xd41
CPU revision : 0

processor : 7
BogoMIPS : 26.00
Features : fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp
CPU implementer : 0x41
CPU architecture: 8
CPU variant : 0x1
CPU part : 0xd41
CPU revision : 0

<<< /proc/meminfo >>>

MemTotal:        3722532 kB
MemFree:           93368 kB
MemAvailable:    1233112 kB
Buffers:            1184 kB
Cached:          1165620 kB
SwapCached:         7192 kB
Active:          1655980 kB
Inactive:         552632 kB
Active(anon):     797528 kB
Inactive(anon):   278208 kB
Active(file):     858452 kB
Inactive(file):   274424 kB
Unevictable:        5608 kB
Mlocked:            5608 kB
SwapTotal:       1845300 kB
SwapFree:         707596 kB
Dirty:             18696 kB
Writeback:             0 kB
AnonPages:       1045020 kB
Mapped:           755216 kB
Shmem:             30352 kB
KReclaimable:     146720 kB
Slab:             355788 kB
SReclaimable:      71908 kB
SUnreclaim:       283880 kB
KernelStack:       68320 kB
ShadowCallStack:   17124 kB
PageTables:       113796 kB
SecPageTables:         0 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:     3706564 kB
Committed_AS:   195124268 kB
VmallocTotal:   257687552 kB
VmallocUsed:      209960 kB
VmallocChunk:          0 kB
Percpu:             9216 kB
AnonHugePages:         0 kB
ShmemHugePages:        0 kB
ShmemPmdMapped:        0 kB
FileHugePages:         0 kB
FilePmdMapped:         0 kB
CmaTotal:         360448 kB
CmaFree:            6488 kB
```

[dave-io]: https://dave.io
[email-form]: https://apption.co/app_forms/d2abf59c
[loop-manage]: https://www.loopdl.co.uk/customer/manage
[loop-support]: https://www.loopdl.co.uk/customer/support
[aida64]: https://play.google.com/store/apps/details?id=com.finalwire.aida64
