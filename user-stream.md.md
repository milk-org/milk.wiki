# Image Streams

Data (images, vectors) are held in shared memory for fast read/write access. This is implemented with the ImageStreamIO library.

## Inspecting streams

To view current streams on system and monitor their activity:
```
milk-streamCTRL
```

To inspect a single stream:
```
milk-shmimmon streamname
```

## Logging streams to filesystem

