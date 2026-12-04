# TensorFlow Compatibility Issue for Blocking Metrics

## Problem

The pre-trained blocking detection model (`falco_fulldata_oct11.h5`) was saved with TensorFlow 2.4-2.10 and uses the `groups` parameter in `Conv2DTranspose` layers. **TensorFlow 2.17+ removed support for this parameter**, making the model incompatible.

## Solution

**Use TensorFlow 2.16 or earlier** until a new model file is available:

```bash
# Conda (recommended)
conda install -c conda-forge 'tensorflow>=2.0,<2.17'

# Pip
pip install 'tensorflow>=2.0,<2.17'
```

## Why Not Just Convert?

The model file cannot be automatically converted because:

1. It's a complex U-Net/ResNet152 architecture with custom skip connections
2. The ResNet152 backbone has specific layer references that break during deserialization
3. Simply removing 'groups' parameter causes "disconnected nodes" errors in Keras
4. The model needs to be re-trained and saved with TensorFlow 2.18+

## Long-term Solution

The model should be re-saved with current TensorFlow. Contact:
- Elina Valkonen (original author)
- Jiwoo Lee (PCMDI contact)

Or re-train using the original training script with TensorFlow 2.18+.

## Temporary Workaround Attempted

Multiple approaches were tried:
- ✗ Modifying HDF5 config - broke model structure
- ✗ Wrapper class - broke Keras deserialization  
- ✗ Monkey-patching - broke functional model graph
- ✗ from_config patching - disconnected nodes error

None work because Keras's internal deserialization requires the exact layer structure.

## Recommendation

**Update environment file and documentation to pin TensorFlow < 2.17**

This ensures users don't encounter this issue.
