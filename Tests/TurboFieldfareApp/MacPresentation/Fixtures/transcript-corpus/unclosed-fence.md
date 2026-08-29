以下是翻译结果：

目前的内核如下：

```metal
kernel void reduce(device float *out [[buffer(0)]],
                   device const float *in [[buffer(1)]],
                   uint tid [[thread_position_in_threadgroup]]) {
    out[tid] = in[tid] * 2.0f;
```