Edit `/boot/firmware/config.txt` for I2C configuration:
```bash
dtparam=i2c_arm=on,i2c_arm_baudrate=50000
```

The usual baudrate is 100kHz. Wished resolution ~30kHz