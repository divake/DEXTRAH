# CLAUDE.md - DEXTRAH Modifications for Isaac Lab v2.3.2 Compatibility

This document tracks all modifications made to the original DEXTRAH repository to ensure compatibility with Isaac Lab v2.3.2 (Isaac Sim 5.1.0).

## Original Repository
- **Source:** https://github.com/NVlabs/DEXTRAH
- **Original Isaac Lab Version:** v2.2.1
- **Fork Date:** 2026-02-27

## Important: Asset Files
This fork does NOT include the large USD/OBJ asset files. You must download them from the original NVlabs repository:

```bash
# Clone original repo to get LFS assets
git clone https://github.com/NVlabs/DEXTRAH.git /tmp/dextrah_original
cd /tmp/dextrah_original
git lfs pull

# Copy assets to this repo
cp -r dextrah_lab/assets/visdex_objects/ /path/to/this/repo/dextrah_lab/assets/
cp -r dextrah_lab/assets/primitives/ /path/to/this/repo/dextrah_lab/assets/
cp -r dextrah_lab/assets/scene_objects/ /path/to/this/repo/dextrah_lab/assets/
cp dextrah_lab/assets/kuka_allegro/*.usd /path/to/this/repo/dextrah_lab/assets/kuka_allegro/
```

## Target Environment
- **Isaac Lab Version:** v2.3.2
- **Isaac Sim Version:** 5.1.0
- **Python Version:** 3.11
- **Conda Environment:** env_py311

---

## Changes Made

### 1. `dextrah_lab/rl_games/train.py`

**Issue:** `dump_pickle` function was removed from `isaaclab.utils.io` in Isaac Lab v2.3.2

**Fix:** Replaced `dump_pickle` import with standard Python `pickle` module

```python
# BEFORE (lines 61, 84):
from isaaclab.utils.io import dump_pickle, dump_yaml

# AFTER:
from isaaclab.utils.io import dump_yaml
import pickle
```

```python
# BEFORE (lines 142-143):
dump_pickle(os.path.join(log_root_path, log_dir, "params", "env.pkl"), env_cfg)
dump_pickle(os.path.join(log_root_path, log_dir, "params", "agent.pkl"), agent_cfg)

# AFTER (lines 142-147):
# Pickle dump for compatibility with Isaac Lab v2.3.2
with open(os.path.join(log_root_path, log_dir, "params", "env.pkl"), 'wb') as f:
    pickle.dump(env_cfg, f)
with open(os.path.join(log_root_path, log_dir, "params", "agent.pkl"), 'wb') as f:
    pickle.dump(agent_cfg, f)
```

### 2. `dextrah_lab/distillation/run_distillation.py`

**Issue:** Same `dump_pickle` import issue (though function was imported but not used)

**Fix:** Removed unused `dump_pickle` from import

```python
# BEFORE (line 58):
from isaaclab.utils.io import dump_pickle, dump_yaml

# AFTER:
from isaaclab.utils.io import dump_yaml
```

### 3. `dextrah_lab/distillation/run_distillation_transformer.py`

**Issue:** Same `dump_pickle` import issue (though function was imported but not used)

**Fix:** Removed unused `dump_pickle` from import

```python
# BEFORE (line 56):
from isaaclab.utils.io import dump_pickle, dump_yaml

# AFTER:
from isaaclab.utils.io import dump_yaml
```

---

## External Dependencies Fixed (NOT in this repo)

### 4. `urdfpy` Package (System-wide fix)

**Issue:** `urdfpy` uses deprecated `np.float` which was removed in NumPy 1.24+

**Location:** `/home/divake/miniconda3/envs/env_py311/lib/python3.11/site-packages/urdfpy/urdf.py`

**Fix:** Line 898 - Changed `np.float` to `np.float64`

```python
# BEFORE (line 898):
value = np.asanyarray(value).astype(np.float)

# AFTER:
value = np.asanyarray(value).astype(np.float64)
```

**Note:** This fix is applied to the installed package, not to this repository. If you reinstall urdfpy, you may need to reapply this fix.

---

## Prerequisites

Before running DEXTRAH, ensure:

1. **Git LFS files are pulled:**
   ```bash
   cd /mnt/ssd1/divake/robo_uncertain/repos/DEXTRAH
   git lfs pull

   cd /mnt/ssd1/divake/robo_uncertain/repos/FABRICS
   git lfs pull
   ```

2. **DEXTRAH textures are downloaded:**
   - Download from: https://huggingface.co/datasets/nvidia/dextrah_textures/blob/main/textures.zip
   - Extract to: `dextrah_lab/assets/`

3. **FABRICS is installed:**
   ```bash
   cd /mnt/ssd1/divake/robo_uncertain/repos/FABRICS
   pip install -e .
   ```

4. **urdfpy is patched** (see section 4 above)

---

## Running DEXTRAH

### Teacher Training (Privileged RL)
```bash
cd /mnt/ssd1/divake/robo_uncertain/repos/DEXTRAH/dextrah_lab/rl_games

conda run -n env_py311 python train.py --headless \
  --task=Dextrah-Kuka-Allegro \
  --num_envs 4096 \
  env.objects_dir=visdex_objects \
  env.max_pose_angle=45.0 \
  agent.wandb_activate=False \
  agent.params.config.minibatch_size=16384 \
  agent.params.config.central_value_config.minibatch_size=16384
```

### Quick Test (fewer environments)
```bash
conda run -n env_py311 python train.py --headless \
  --task=Dextrah-Kuka-Allegro \
  --num_envs 64 \
  --max_iterations 10 \
  env.objects_dir=visdex_objects \
  env.max_pose_angle=45.0 \
  agent.wandb_activate=False \
  agent.params.config.minibatch_size=64 \
  agent.params.config.central_value_config.minibatch_size=64
```

---

## Known Deprecation Warnings (Safe to Ignore)

1. `actuator_cfg.py is deprecated` - Use ImplicitActuatorCfg from isaaclab.actuators
2. `DirectRLEnvCfg.num_actions is deprecated` - Use action_space instead
3. `torch.cuda.amp.GradScaler(args...)` - Use torch.amp.GradScaler('cuda', args...)
4. `warp.sim module is deprecated` - Will be removed in warp v1.10

---

## Verification

Successfully tested on 2026-02-27:
- Training completed with 64 environments, 3 epochs
- FPS: ~1800 steps/sec
- Checkpoint saved successfully

---

## Contact

- **Modified by:** Claude (Anthropic AI Assistant)
- **Original Authors:** NVIDIA (NVlabs)
- **Project:** IROS 2026 - Uncertainty Decomposition for Robot Manipulation
