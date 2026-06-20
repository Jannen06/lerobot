# 1. Activate your environment (run this every terminal)
cd ~/PATH-TO-REPO/lerobot
source .venv/bin/activate
unset PYTHONPATH
unset AMENT_PREFIX_PATH

# 2. Teleoperate (test robot moves before recording)
lerobot-teleoperate --robot.type=so100 --robot.port=/dev/ttyUSB0

# 3. Record demonstrations
lerobot-record --robot.type=so100 --dataset.repo_id=jan024/desk_hero_task

# 4. Train (run this on cluster via SSH)
lerobot-train --policy.type act --dataset.repo_id jan024/desk_hero_task --policy.repo_id jan024/desk_hero_model --output_dir outputs/train/desk_hero

# 5. Evaluate on robot
lerobot-eval --policy.type act --policy.pretrained_path outputs/train/desk_hero/checkpoints/last --eval.use_async_envs false

# camera record
lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyUSB0 \
  --dataset.repo_id=jan024/pen_to_holder \
  --dataset.single_task="Pick up pen and place it in the cup" \
  --robot.cameras.overhead.index=/dev/video4