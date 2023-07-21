# Sensor class and related classes
![sensor](https://github.com/nikolaradulov/slambench/assets/115038680/4d9f94be-7f55-4bb1-a107-b53fa83edf23)
# SLAMFrame
### class **SLAMFrame** <br />
  [**TimeStamp** Timestamp; **Sensor** *FrameSensor; **uint32_t** size_if_variable_sized_; **void ***data_;]
### class **SLAMInMemoryFrame** : public **SLAMFrame**
### class **DeserialisedFrame** : public **SLAMFrame**
### class **SLAMFileFrame** : public **SLAMFrame**
### class **TxtFileFrame** : public **SLAMFileFrame**
### class **ImageFileFrame** : public **SLAMFileFrame**
