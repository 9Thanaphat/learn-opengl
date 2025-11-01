# ====== CONFIG ======
CXX       = g++
CXXFLAGS  = -std=c++17 -Wall -Iglad/include
LDFLAGS   = -lglfw -ldl -lGL
SRC       = main.cpp glad/src/glad.c
TARGET    = hello_window

# ====== BUILD ======
all: $(TARGET)

$(TARGET): $(SRC)
	$(CXX) $(SRC) -o $(TARGET) $(CXXFLAGS) $(LDFLAGS)

# ====== CLEAN ======
clean:
	rm -f $(TARGET)
