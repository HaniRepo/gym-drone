# Crazyflie Camera Safety Oracle

This project evaluates obstacle avoidance for a simulated Crazyflie UAV using four stages:

1. Geometry-based controller  
2. Geometry controller with camera perception monitoring  
3. Geometry controller with perception and state estimation  
4. Fully closed-loop camera-based safety oracle  

The final method uses:

```text
Virtual Camera → Perception → State Estimation → Safety Oracle → UAV Command
```

## Run the comparison
```bashe
python -m gym_pybullet_drones.predictiveMonitoringControl.compare_oracle_experiments --trials 1 --duration_sec 200
```
Generate paper figures
```bashe
python -m gym_pybullet_drones.predictiveMonitoringControl.plot_paper_diagnostics \
    --comparison_dir results/oracle_comparison/<run_folder>
```
The generated results include trajectory, clearance, risk, speed, intervention metrics, and per-obstacle diagnostic figures.

## Main result

The closed-loop camera oracle successfully avoids four coloured obstacles and reaches the goal without using ground-truth obstacle coordinates for control.

## Next step

The next stage is to transfer the same perception, state-estimation, and safety-oracle pipeline from simulation to a physical Crazyflie using a real camera. The first hardware task is stationary camera detection and distance calibration before autonomous flight.
