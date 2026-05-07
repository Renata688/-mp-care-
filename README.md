# -mp-care-
Te iubesc și vreau să ne împăcăm 
import { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion, AnimatePresence } from "framer-motion";

export default function ReconciliationVideo() {
  const [step, setStep] = useState(0);

  const messages = [
    "Hei... știu că între noi au fost lucruri complicate.",
    "Nu sunt aici să pun presiune sau să grăbesc ceva.",
    "Doar am vrut să-ți arăt că încă îmi pasă și îmi pare rău pentru ce a durut.",
    "Dacă vrei, putem vorbi liniștit. Dacă nu, respect asta.",
    "Indiferent ce alegi, îți doresc bine și liniște."
  ];

  const images = [
    "https://images.unsplash.com/photo-1529333166437-7750a6dd5a70",
    "https://images.unsplash.com/photo-1520975916090-3105956dac38",
    "https://images.unsplash.com/photo-1511988617509-a57c8a288659"
  ];

  return (
    <div className="flex items-center justify-center min-h-screen bg-black p-4">
      {/* optional background music */}
      <audio autoPlay loop>
        <source src="https://cdn.pixabay.com/audio/2022/10/30/audio_7c7a5c5d6b.mp3" type="audio/mpeg" />
      </audio>

      <Card className="w-full max-w-xl text-center bg-white">
        <CardContent className="p-6">
          {/* image slideshow */}
          <div className="mb-4">
            <AnimatePresence mode="wait">
              <motion.img
                key={step % images.length}
                src={images[step % images.length]}
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                exit={{ opacity: 0 }}
                transition={{ duration: 0.8 }}
                className="rounded-xl w-full h-56 object-cover"
              />
            </AnimatePresence>
          </div>

          {/* message */}
          <motion.div
            key={step}
            initial={{ opacity: 0, y: 10 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.6 }}
            className="text-lg font-medium mb-6"
          >
            {messages[step]}
          </motion.div>

          <div className="flex flex-col gap-3">
            {step < messages.length - 1 ? (
              <Button onClick={() => setStep(step + 1)}>
                Continuă
              </Button>
            ) : (
              <Button onClick={() => setStep(0)}>
                Reia mesajul
              </Button>
            )}
          </div>
        </CardContent>
      </Card>
    </div>
  );
}