HEIS KONADU, [20/10/2025 2:02 pm]
import { useEffect, useRef, useState } from "react";
import { Canvas, useFrame } from "@react-three/fiber";
import { OrbitControls, Grid } from "@react-three/drei";
import * as THREE from "three";
import { Card } from "./ui/card";
import { HumanCharacter } from "./HumanCharacter";

interface Position {
  x: number;
  z: number;
}

interface Entity extends Position {
  vx?: number;
  vz?: number;
  id?: number;
}

interface GameState {
  player: Position;
  police: Entity[];
  loot: Entity[];
  money: number;
  wantedLevel: number;
  gameOver: boolean;
}

const Player = ({ position, onMove }: { position: Position; onMove: (pos: Position) => void }) => {
  const keysPressed = useRef<{ [key: string]: boolean }>({});
  const [isMoving, setIsMoving] = useState(false);

  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      keysPressed.current[e.key.toLowerCase()] = true;
    };

    const handleKeyUp = (e: KeyboardEvent) => {
      keysPressed.current[e.key.toLowerCase()] = false;
    };

    window.addEventListener("keydown", handleKeyDown);
    window.addEventListener("keyup", handleKeyUp);

    return () => {
      window.removeEventListener("keydown", handleKeyDown);
      window.removeEventListener("keyup", handleKeyUp);
    };
  }, []);

  useFrame(() => {
    const speed = 0.15;
    let newX = position.x;
    let newZ = position.z;

    const moving = 
      keysPressed.current["w"]  
      keysPressed.current["s"]  
      keysPressed.current["a"]  
      keysPressed.current["d"] 
      keysPressed.current["arrowup"] 
      keysPressed.current["arrowdown"] 
      keysPressed.current["arrowleft"] 
      keysPressed.current["arrowright"];

    setIsMoving(moving);

    if (keysPressed.current["w"]  keysPressed.current["arrowup"]) newZ -= speed;
    if (keysPressed.current["s"]  keysPressed.current["arrowdown"]) newZ += speed;
    if (keysPressed.current["a"]  keysPressed.current["arrowleft"]) newX -= speed;
    if (keysPressed.current["d"]  keysPressed.current["arrowright"]) newX += speed;

    // Keep player in bounds
    newX = Math.max(-18, Math.min(18, newX));
    newZ = Math.max(-18, Math.min(18, newZ));

    if (newX !== position.x  newZ !== position.z) {
      onMove({ x: newX, z: newZ });
    }
  });

  return (
    <HumanCharacter
      position={[position.x, 0, position.z]}
      color="#06b6d4"
      emissive="#06b6d4"
      isMoving={isMoving}
    />
  );
};

const Police = ({ police, playerPos }: { police: Entity[]; playerPos: Position }) => {
  return (
    <>
      {police.map((cop) => (
        <HumanCharacter
          key={cop.id}
          position={[cop.x, 0, cop.z]}
          color="#ef4444"
          emissive="#ef4444"
          isMoving={true}
        />
      ))}
    </>
  );
};

const Loot = ({ loot }: { loot: Entity[] }) => {
  return (
    <>
      {loot.map((item) => (
        <mesh key={item.id} position={[item.x, 0.3, item.z]} rotation={[0, 0, 0]}>
          <boxGeometry args={[0.4, 0.4, 0.4]} />
          <meshStandardMaterial
            color="#fbbf24"
            emissive="#fbbf24"
            emissiveIntensity={2}
            toneMapped={false}
          />
          <pointLight color="#fbbf24" intensity={2} distance={3} />
        </mesh>
      ))}
    </>
  );
};

const Scene = ({
  gameState,
  onPlayerMove,
  onGameUpdate,
}: {
  gameState: GameState;
  onPlayerMove: (pos: Position) => void;
  onGameUpdate: (update: Partial<GameState>) => void;
}) => {
  useFrame(() => {
    if (gameState.gameOver) return;

    // Update police positions - AGGRESSIVE AI
    const updatedPolice = gameState.police.map((cop) => {
      let newX = cop.x + (cop.vx  0);
      let newZ = cop.z + (cop.vz  0);
      let newVx = cop.vx  0;
      let newVz = cop.vz  0;

      // Bounce off walls
      if (newX < -18  newX > 18) newVx *= -1;
      if (newZ < -18  newZ > 18) newVz *= -1;

HEIS KONADU, [20/10/2025 2:02 pm]
// Always chase player aggressively
      const dx = gameState.player.x - newX;
      const dz = gameState.player.z - newZ;
      const dist = Math.sqrt(dx * dx + dz * dz);
      
      if (dist > 0) {
        // Base aggression
        const baseAggression = 0.015;
        
        // Increase aggression with wanted level (multiplier effect)
        const wantedMultiplier = 1 + (gameState.wantedLevel * 0.3);
        
        // Even more aggressive when close to player
        const proximityBoost = dist < 5 ? 1.5 : 1.0;
        
        const totalAggression = baseAggression * wantedMultiplier * proximityBoost;
        
        newVx += (dx / dist) * totalAggression;
        newVz += (dz / dist) * totalAggression;
      }

      // Higher speed limit, scales with wanted level
      const baseMaxSpeed = 0.12;
      const maxSpeed = baseMaxSpeed + (gameState.wantedLevel * 0.02);
      
      const currentSpeed = Math.sqrt(newVx * newVx + newVz * newVz);
      if (currentSpeed > maxSpeed) {
        newVx = (newVx / currentSpeed) * maxSpeed;
        newVz = (newVz / currentSpeed) * maxSpeed;
      }

      return {
        ...cop,
        x: newX,
        z: newZ,
        vx: newVx,
        vz: newVz,
      };
    });

    // Check collision with loot
    const updatedLoot = gameState.loot.filter((item) => {
      const dx = gameState.player.x - item.x;
      const dz = gameState.player.z - item.z;
      const distance = Math.sqrt(dx * dx + dz * dz);

      if (distance < 1) {
        onGameUpdate({
          money: gameState.money + 100,
          wantedLevel: Math.min(5, gameState.wantedLevel + 1),
        });
        return false;
      }
      return true;
    });

      // Check collision with police - larger detection radius
      for (const cop of updatedPolice) {
        const dx = gameState.player.x - cop.x;
        const dz = gameState.player.z - cop.z;
        const distance = Math.sqrt(dx * dx + dz * dz);

        if (distance < 1.2) {
          onGameUpdate({ gameOver: true });
          return;
        }
      }

    onGameUpdate({
      police: updatedPolice,
      loot: updatedLoot,
    });
  });

  return (
    <>
      <ambientLight intensity={0.2} />
      <hemisphereLight intensity={0.3} groundColor="#1a1f2e" />
      
      <Player position={gameState.player} onMove={onPlayerMove} />
      <Police police={gameState.police} playerPos={gameState.player} />
      <Loot loot={gameState.loot} />

      {/* Ground */}
      <mesh rotation={[-Math.PI / 2, 0, 0]} position={[0, 0, 0]} receiveShadow>
        <planeGeometry args={[40, 40]} />
        <meshStandardMaterial color="#1a1f2e" metalness={0.6} roughness={0.4} />
      </mesh>

      {/* Grid */}
      <Grid
        args={[40, 40]}
        cellSize={2}
        cellThickness={0.5}
        cellColor="#2a3548"
        sectionSize={10}
        sectionThickness={1}
        sectionColor="#3a4558"
        fadeDistance={50}
        fadeStrength={1}
        followCamera={false}
      />

      {/* Boundaries */}
      {[-20, 20].map((x) => (
        <mesh key={wall-x-${x}} position={[x, 1, 0]}>
          <boxGeometry args={[0.5, 2, 40]} />
          <meshStandardMaterial color="#2a3548" transparent opacity={0.5} />
        </mesh>
      ))}
      {[-20, 20].map((z) => (
        <mesh key={wall-z-${z}} position={[0, 1, z]}>
          <boxGeometry args={[40, 2, 0.5]} />
          <meshStandardMaterial color="#2a3548" transparent opacity={0.5} />
        </mesh>
      ))}
    </>
  );
};

export const GameCanvas3D = () => {
  const [gameState, setGameState] = useState<GameState>({
    player: { x: 0, z: 0 },
    police: [],
    loot: [],
    money: 0,
    wantedLevel: 0,
    gameOver: false,
  });

  useEffect(() => {
    initializeGame();
  }, []);

  const initializeGame = () => {
    const initialLoot: Entity[] = [];
    for (let i = 0; i < 15; i++) {
      initialLoot.push({
        x: (Math.random() - 0.5) * 32,
        z: (Math.random() - 0.5) * 32,
        id: i,
      });
    }

HEIS KONADU, [20/10/2025 2:02 pm]
const initialPolice: Entity[] = [];
    for (let i = 0; i < 6; i++) {
      initialPolice.push({
        x: (Math.random() - 0.5) * 30,
        z: (Math.random() - 0.5) * 30,
        vx: (Math.random() - 0.5) * 0.15,
        vz: (Math.random() - 0.5) * 0.15,
        id: i,
      });
    }

    setGameState({
      player: { x: 0, z: 0 },
      police: initialPolice,
      loot: initialLoot,
      money: 0,
      wantedLevel: 0,
      gameOver: false,
    });
  };

  const handlePlayerMove = (pos: Position) => {
    setGameState((prev) => ({ ...prev, player: pos }));
  };

  const handleGameUpdate = (update: Partial<GameState>) => {
    setGameState((prev) => ({ ...prev, ...update }));
  };

  const restartGame = () => {
    initializeGame();
  };

  return (
    <div className="relative">
      <Card className="p-4 bg-card border-border">
        <div className="w-full h-[600px] rounded-lg overflow-hidden border-2 border-primary/30">
          <Canvas
            camera={{ position: [0, 25, 25], fov: 50 }}
            shadows
            gl={{ antialias: true, alpha: false }}
          >
            <color attach="background" args={["#0a0e1a"]} />
            <fog attach="fog" args={["#0a0e1a", 30, 60]} />
            
            <Scene
              gameState={gameState}
              onPlayerMove={handlePlayerMove}
              onGameUpdate={handleGameUpdate}
            />
            
            <OrbitControls
              enablePan={false}
              minDistance={15}
              maxDistance={40}
              maxPolarAngle={Math.PI / 2.5}
            />
          </Canvas>
        </div>
      </Card>

      <div className="absolute top-8 left-8 space-y-2 pointer-events-none">
        <div className="bg-card/90 backdrop-blur px-4 py-2 rounded-lg border border-border">
          <div className="text-success text-2xl font-bold text-glow-gold">
            ${gameState.money}
          </div>
        </div>
        <div className="bg-card/90 backdrop-blur px-4 py-2 rounded-lg border border-destructive/50">
          <div className="flex items-center gap-2">
            <span className="text-muted-foreground text-sm">WANTED</span>
            <div className="flex gap-1">
              {[...Array(5)].map((_, i) => (
                <div
                  key={i}
                  className={`w-3 h-3 ${
                    i < gameState.wantedLevel
                      ? "bg-destructive text-glow-red"
                      : "bg-muted"
                  } rounded-sm`}
                />
              ))}
            </div>
          </div>
        </div>
      </div>

      {gameState.gameOver && (
        <div className="absolute inset-0 flex items-center justify-center bg-background/80 backdrop-blur pointer-events-auto">
          <Card className="p-8 text-center bg-card border-destructive">
            <h2 className="text-4xl font-bold text-destructive text-glow-red mb-4">
              BUSTED!
            </h2>
            <p className="text-xl text-foreground mb-2">
              Final Score: ${gameState.money}
            </p>
            <p className="text-muted-foreground mb-6">
              The cops got you this time.
            </p>
            <button
              onClick={restartGame}
              className="px-6 py-3 bg-primary text-primary-foreground rounded-lg font-bold hover:scale-105 transition-transform box-glow-cyan"
            >
            </button>
          </Card>
        </div>
      )}
    </div>
  );
};

