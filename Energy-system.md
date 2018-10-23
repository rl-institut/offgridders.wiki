The current micro grid system optimized by oemof can be vizualized with the following flowchart. 

            input/output    bus_fuel        bus_electricity     flow

                    |               |               |

                    |               |               |

source: pv          |------------------------------>|       pv_generate (fix)

                    |               |               |

source: fossil_fuel |-------------->|               |       fossil_fuel_in (var)

                    |               |               |

trafo: generator    |<--------------|               |       fossil_fuel_use (var)

                    |------------------------------>|       generate (var)

                    |               |               |

sink: demand        |<------------------------------|       demand_supply (fix)

                    |               |               |

sink: excess        |<------------------------------|       excess_supply (var)

                    |               |               |

storage: battery    |<------------------------------|       store (var)

                    |------------------------------>|       feed_in_stored (var)
