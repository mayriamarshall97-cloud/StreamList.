import React, { useState, useCallback, useEffect } from "react";
import AddEventForm from "./AddEventForm";
import EventCard from "./EventCard";

const StreamList = () => {
  const [events, setEvents] = useState(() => {
    const savedEvents = localStorage.getItem("events");
    return savedEvents ? JSON.parse(savedEvents) : [];
  });

  // Save to localStorage whenever events change
  useEffect(() => {
    localStorage.setItem("events", JSON.stringify(events));
  }, [events]);

  // Add Event
  const handleAddEvent = useCallback((newEvent) => {
    setEvents((prevEvents) => [...prevEvents, newEvent]);
  }, []);

  // Delete Event
  const handleDeleteEvent = useCallback((id) => {
    setEvents((prevEvents) =>
      prevEvents.filter((event) => event.id !== id)
    );
  }, []);

  return (
    <div className="container">
      <AddEventForm onAddEvent={handleAddEvent} />

      <div className="event-list">
        {events.length === 0 ? (
          <p className="empty">No events added yet.</p>
        ) : (
          events.map((event) => (
            <EventCard
              key={event.id}
              event={event}
              onDelete={handleDeleteEvent}
            />
          ))
        )}
      </div>
    </div>
  );
};

export default StreamList;
